---
type: CommandRun
title: Blocked curl piped to python3 security scan
description: Terminal command blocked by HIGH security scan for pipe-to-interpreter pattern
resource: agentmemory://observation/obs_mtlp10bg_5855f856a6db
tags: ["security scan", "pipe to interpreter", "curl | python3", "remote code execution prevention", "commandrun"]
timestamp: 2026-09-03T15:42:05.016482+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 5
confidence: 1
---
# Summary

A terminal command attempting to download the Kilo AI gateway API reference via curl and pipe it directly to python3 was blocked by a security scan. The pipe-to-interpreter pattern was flagged as HIGH risk because remote content would be executed without inspection. The system suggested using tirith run or vet as safer alternatives, or enabling single-query mode in config.yaml.

## Facts
- Command: curl -s https://kilo.ai/docs/gateway/api-reference | python3 /tmp/strip.py
- Exit code: -1, status: blocked
- Reason: Pipe to interpreter — downloaded content executed without inspection
- Suggested alternatives: tirith run https://kilo.ai/docs/gateway/api-reference or vet https://kilo.ai/docs/gateway/api-reference
- Config override: approvals.single_query_mode: approve in config.yaml

## Concepts
- security scan
- pipe to interpreter
- curl | python3
- remote code execution prevention

## Files
- `/tmp/strip.py`

_Importance: 5 · Confidence: 1_
