---
type: file_write
title: Write Hermes request dump analysis script
description: Python script to inspect latest request_dump_*.json and report token usage
resource: agentmemory://observation/obs_muqhwjy2_505d90d86277
tags: ["token counting", "request dump analysis", "Hermes sessions", "file_write"]
timestamp: 2026-10-02T05:01:13.080641+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

A helper script was written to inspect the latest Hermes request dump. It parses the JSON request, breaks down token usage by message role and tool schema, and prints a total request estimate. Useful for diagnosing prompt size and context bloat.

## Facts
- File written to /tmp/hermes-verify-dump2.py (1319 bytes)
- Script loads newest ~/.hermes/sessions/request_dump_*.json by mtime
- Reports request keys, per-role message char/token counts, tool schema sizes, and total request token estimate
- Uses chars/3.6 heuristic for token estimation
- Lint status: ok

## Concepts
- token counting
- request dump analysis
- Hermes sessions

## Files
- `/tmp/hermes-verify-dump2.py`

_Importance: 2 · Confidence: 1_
