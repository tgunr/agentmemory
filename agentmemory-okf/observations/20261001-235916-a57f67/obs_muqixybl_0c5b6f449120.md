---
type: CommandRun
title: Token overhead measurement results
description: Ran measure_token_overhead.py to analyze per-request token usage
resource: agentmemory://observation/obs_muqixybl_0c5b6f449120
tags: ["token overhead measurement", "AI agent prompt analysis", "system prompt token usage", "commandrun"]
timestamp: 2026-10-02T05:30:17.981865+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A Python script measured token overhead across 40 captured AI requests, revealing that 64% of each request (33,958 tokens) is fixed overhead dominated by tool schemas and system prompt sections, with the Skills sections consuming the most system prompt tokens.

## Facts
- Averaged 40 captured requests
- Tool schemas: 22,542 tokens per request
- System prompt: 11,417 tokens per request
- Conversation: 18,952 tokens per request
- Total: 52,910 tokens per request
- Fixed overhead: 33,958 tokens (64% of every request)
- Largest system-prompt section: "## Skills (mandatory)" at 4,667 tokens
- Second largest: "## Skills" at 1,610 tokens

## Concepts
- token overhead measurement
- AI agent prompt analysis
- system prompt token usage

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/measure_token_overhead.py`

_Importance: 5 · Confidence: 1_
