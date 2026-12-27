---
type: CommandRun
title: Token audit shows 64% fixed overhead per LLM request
description: Ran token_audit.py on 40 captured requests from /tmp
resource: agentmemory://observation/obs_muqj41w3_8e2e4aa505a5
tags: ["LLM token audit", "fixed overhead", "system prompt", "tool schemas", "토큰 감사", "commandrun"]
timestamp: 2026-10-02T05:35:02.545314+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 6
confidence: 1
---
# Summary

A token audit script was run against 40 captured LLM requests, revealing that fixed overhead (tool schemas plus system prompt) accounts for 64% of token usage per request. The remaining tokens go to conversation history. This indicates significant prompt/schema bloat that could be optimized to reduce costs and latency.

## Facts
- Script executed: /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py
- Averaged 40 captured requests; total avg per request is 52,910 tokens
- Tool schemas consume 22,542 tokens, system prompt 11,417 tokens, conversation 18,952 tokens per request
- Fixed overhead is 33,958 tokens, equal to 64% of every request

## Concepts
- LLM token audit
- fixed overhead
- system prompt
- tool schemas
- 토큰 감사

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py`

_Importance: 6 · Confidence: 1_
