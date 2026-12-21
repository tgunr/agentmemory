---
type: CommandRun
title: Kilo API anonymous chat test returns empty content
description: Unauthenticated POST to kilo.ai gateway with model openrouter/free succeeded but produced no message content
resource: agentmemory://observation/obs_mt4j7k0p_9cb4d957e366
tags: ["kilo.ai API gateway", "OpenAI-compatible chat completions", "anonymous unauthenticated API access", "openrouter free model routing", "reasoning tokens consuming completion budget", "empty/null message content", "commandrun"]
timestamp: 2026-08-22T15:27:07.796679+00:00
source: agentmemory
session_id: 20260822_095808_7caa9b
importance: 4
confidence: 1
---
# Summary

An anonymous (no auth) chat request to the kilo.ai gateway using the free "openrouter/free" model returned HTTP success with an empty message content field. Token usage showed 18 of 20 completion tokens consumed as reasoning, so the null content is likely reasoning-budget exhaustion rather than an auth or routing failure. This matters when diagnosing whether anonymous free-model access works reliably and what token settings are needed.

## Facts
- Request: POST https://api.kilo.ai/api/gateway/chat/completions with model "openrouter/free", user message "Reply with exactly: pong", max_tokens 20, no Authorization header, Safari User-Agent string
- HTTP response was success (exit_code 0, duration ~1.79s) and response choices[0].message.content was None (empty/null)
- Usage: prompt_tokens 467, completion_tokens 20, total_tokens 487, cost 0, is_byok False
- completion_tokens_details.reasoning_tokens was 18 of 20 completion tokens, indicating the model spent almost the entire budget on reasoning and emitted no visible content
- prompt_tokens_details showed 0 cached tokens and 0 cache write tokens

## Concepts
- kilo.ai API gateway
- OpenAI-compatible chat completions
- anonymous unauthenticated API access
- openrouter free model routing
- reasoning tokens consuming completion budget
- empty/null message content

_Importance: 4 · Confidence: 1_
