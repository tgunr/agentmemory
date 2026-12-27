---
type: CommandRun
title: Inspected agentmemory stderr logs
description: Compression failures, circuit breaker state, and export stats in /tmp/agentmemory.stderr.log
resource: agentmemory://observation/obs_mt5kzwny_950458ca31d9
tags: ["agentmemory", "LLM compression", "circuit breaker", "OpenAI API 404", "OTel WebSocket", "commandrun"]
timestamp: 2026-08-23T09:04:56.346225+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 6
confidence: 1
---
# Summary

The command tailed agentmemory stderr and filtered for error-related lines. The log shows observations are being captured, but LLM compression is failing because the configured model llama3.2:3b is unavailable; the circuit breaker also opened for some observations. Exports still completed with the reported counts, and OTel WebSocket errors were present.

## Facts
- Compression failed repeatedly with OpenAI API error 404: model 'llama3.2:3b' not found
- Several observations also failed with circuit_breaker_open
- Export complete entries reported 500 sessions, 1529 total sessions, 7755 observations, 2770 memories, and 60 summaries
- One export entry reported 1 session, 1529 total sessions, 2 observations, 2770 memories, and 60 summaries
- [OTel] WebSocket error entries appeared in the log tail
- Observed session IDs included 20260823_032413_ed8968 and 20260823_033321_4f95ae

## Concepts
- agentmemory
- LLM compression
- circuit breaker
- OpenAI API 404
- OTel WebSocket

## Files
- `/tmp/agentmemory.stderr.log`

_Importance: 6 · Confidence: 1_
