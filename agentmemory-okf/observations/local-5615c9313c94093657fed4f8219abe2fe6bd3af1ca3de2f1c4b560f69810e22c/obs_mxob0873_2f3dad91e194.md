---
type: Error
title: Terminal command timed out
description: himalaya envelope search execution failed due to timeout
resource: agentmemory://observation/obs_mxob0873_2f3dad91e194
tags: ["CLI timeout", "himalaya envelope search", "exit code 124", "error"]
timestamp: 2026-12-15T06:11:41.823516+00:00
source: agentmemory
session_id: local-5615c9313c94093657fed4f8219abe2fe6bd3af1ca3de2f1c4b560f69810e22c
importance: 3
confidence: 1
---
# Summary

An attempt to search through envelopes using the himalaya CLI timed out after 120 seconds. The search command was processing a large dataset or a slow query, resulting in exit code 124.

## Facts
- Command: himalaya envelope search --account default --json -s 50 after 2026-12-13
- Timeout duration: 120 seconds
- Exit code: 124 (timeout)
- Output redirected to /tmp/triage-default-after1213.json and /tmp/triage-default-after1213.err

## Concepts
- CLI timeout
- himalaya envelope search
- exit code 124

## Files
- `/tmp/triage-default-after1213.json`
- `/tmp/triage-default-after1213.err`

_Importance: 3 · Confidence: 1_
