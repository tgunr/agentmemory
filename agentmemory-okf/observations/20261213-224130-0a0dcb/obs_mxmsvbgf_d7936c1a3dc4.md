---
type: CommandRun
title: Diagnostic check for agentmemory service failures
description: Investigating summarize failure counts and service health
resource: agentmemory://observation/obs_mxmsvbgf_d7936c1a3dc4
tags: ["search index flush timeout", "circuit breaker", "observability metrics", "agentmemory", "commandrun"]
timestamp: 2026-12-14T04:56:13.503497+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 7
confidence: 1
---
# Summary

A diagnostic command was run to investigate rising 'Summarize failed' errors in the agentmemory service. The output reveals a critical issue where the search index flush is timing out, potentially causing engine instability, and a bug in the diagnostic script itself.

## Facts
- Summarize failure count in /tmp/agentmemory.stderr.log remained stagnant at 568.
- Error log indicates: '[agentmemory] Search index flush did not finish within 4000ms; the engine is probably gone.'
- Circuit breaker state is 'closed'.
- Service version is 0.9.33.
- Health check script failed with AttributeError: 'list' object has no attribute 'items' when parsing functionMetrics.

## Concepts
- search index flush timeout
- circuit breaker
- observability metrics
- agentmemory

## Files
- `/tmp/agentmemory.stderr.log`
- `~/.agentmemory/.env`

_Importance: 7 · Confidence: 1_
