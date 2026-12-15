---
type: CommandRun
title: Compression Recovery
description: Retry endpoint for session recovery with cursor pagination
resource: agentmemory://observation/obs_mwtwn8eu_c16ccdd29a6a
tags: ["compression recovery", "cursor pagination", "commandrun"]
timestamp: 2026-11-23T23:36:35.670958+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

The tool executed a command to recover sessions across multiple rounds using the retry endpoint, employing cursor pagination to handle large datasets. It attempts to recover data with a limit of 100 items per round, adjusting for non-deterministic LLM behavior.

## Facts
- Script path: /path/to/recovery_script.py
- Secret used: [REDACTED_SECRET]
- BASE URL: http://127.0.0.1:3111/agentmemory/compression/retry
- Function: recover_session()

## Concepts
- compression recovery
- cursor pagination

## Files
- `/path/to/recovery_script.py`

_Importance: 4 · Confidence: 1_
