---
type: FileRead
title: Read measure_token_overhead.py token measurement script
description: First 30 of 108 lines from hermes-config-audit scripts directory
resource: agentmemory://observation/obs_muqj3piu_630682ae3362
tags: ["token overhead measurement", "request dump analysis", "LLM cost tracking", "fileread"]
timestamp: 2026-10-02T05:34:46.516444+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

Read the first 30 lines of a Python script that measures actual token overhead from Hermes request dump files. The script analyzes full request bodies including messages and tool schemas to calculate real costs, noting that fixed system prompt and schema costs dominate in long sessions. Only the beginning was visible; the remaining 78 lines were not read.

## Facts
- File path: /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/measure_token_overhead.py
- File size: 3721 bytes, 108 total lines, truncated at line 30
- Script measures real per-request prompt overhead from Hermes request dumps in ~/.hermes/sessions/request_dump_*.json
- Usage: python3 measure_token_overhead.py for last 40 dumps, or pass N for last N dumps
- Cron dumps use request_dump_cron_* naming; interactive/desktop dumps use other names
- Tool schemas and system prompt are fixed costs resent on every request
- Constants: CHARS_PER_TOKEN = 3.6; tok(s) returns len(s) / CHARS_PER_TOKEN

## Concepts
- token overhead measurement
- request dump analysis
- LLM cost tracking

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/measure_token_overhead.py`

_Importance: 5 · Confidence: 1_
