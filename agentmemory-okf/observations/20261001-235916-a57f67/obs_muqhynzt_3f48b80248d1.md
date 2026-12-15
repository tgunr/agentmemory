---
type: file_write
title: Create token usage analysis script
description: Analysis of Hermes session logs to identify token savings levers
resource: agentmemory://observation/obs_muqhynzt_3f48b80248d1
tags: ["token optimization", "MCP servers", "system prompt engineering", "usage auditing", "token estimation", "file_write"]
timestamp: 2026-10-02T05:02:51.638548+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 6
confidence: 1
---
# Summary

A Python script was created to audit the token consumption of the Hermes agent by parsing recent session logs. This enables data-driven decisions on which toolsets, skills, or system prompts to trim to reduce per-request costs and latency.

## Facts
- Script analyzes request_dump_*.json files in ~/.hermes/sessions
- Calculates token distribution across tools, system prompts, and conversation
- Identifies specific token reduction levers such as disabling unused MCP servers, trimming skill sets, and reducing AGENTS.md/persona overhead
- Uses a constant 3.6 divisor for token estimation

## Concepts
- token optimization
- MCP servers
- system prompt engineering
- usage auditing
- token estimation

## Files
- `/tmp/hermes-verify-savings.py`

_Importance: 6 · Confidence: 1_
