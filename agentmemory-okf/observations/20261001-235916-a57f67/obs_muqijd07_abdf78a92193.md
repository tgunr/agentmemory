---
type: CommandRun
title: Token overhead audit reveals 64% fixed prompt overhead
description: Ran measure_token_overhead.py against 40 captured requests
resource: agentmemory://observation/obs_muqijd07_abdf78a92193
tags: ["token overhead measurement", "LLM prompt token counting", "tool schema tokens", "system prompt analysis", "commandrun"]
timestamp: 2026-10-02T05:18:57.172743+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

Executed a token overhead measurement script against 40 captured LLM requests. Results show fixed overhead (tool schemas plus system prompt) consumes 33,958 tokens (64%) out of a 52,910 token average request. The system prompt section "## Skills (mandatory)" alone is 4,667 tokens, and 80 distinct tools contribute to schema overhead.

## Facts
- 40 captured requests averaged for analysis
- Tool schemas consume 22,542 tokens per request on average
- System prompt consumes 11,417 tokens per request on average
- Conversation consumes 18,952 tokens per request on average
- Total average request size is 52,910 tokens
- Fixed overhead is 33,958 tokens, representing 64% of every request
- "## Skills (mandatory)" is the largest system-prompt section at 4,667 tokens
- 80 distinct tools were in flight across sampled requests
- Top tool by token weight: tool_search at 2,896 tokens
- Script location: /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/measure_token_overhead.py

## Concepts
- token overhead measurement
- LLM prompt token counting
- tool schema tokens
- system prompt analysis

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/measure_token_overhead.py`

_Importance: 5 · Confidence: 1_
