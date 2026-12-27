---
type: Search
title: Searched max_tokens references across freefall
description: grep found token-limit usage in config, providers, and structured decisions
resource: agentmemory://observation/obs_mxxgxz9n_d940bd5da08f
tags: ["max_tokens", "token limits", "LLM provider streaming", "search"]
timestamp: 2026-12-21T16:07:50.219823+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

The search located all token-limit call sites across the provider implementations. It shows max_tokens defaults and provider-specific conversions, including Gemini maxOutputTokens and OpenRouter reasoning headroom.

## Facts
- Binary match in src/freefall/decide/__pycache__/structured.cpython-313.pyc was ignored; source match at src/freefall/decide/structured.py:129
- Default max_tokens is 600 at src/freefall/config.py:211
- Gemini maps max_tokens to maxOutputTokens and threads it through live/session code at lines 100, 108-109, 217, 230, 273, 661, 674, 693, and 711
- Vercel passes max_tokens through payload/request/stream at lines 71, 73, 95, and 104
- OpenAI Responses uses max_output_tokens at lines 40 and 47
- OpenRouter adds REASONING_HEADROOM to max_tokens for payload and streams with max_tokens at lines 8-9, 22, 45, 47, 50, 62, 65, and 73
- OpenAI-compatible builds payload with max_tokens at line 23; fake provider uses default 800 at line 92

## Concepts
- max_tokens
- token limits
- LLM provider streaming

## Files
- `src/freefall/decide/structured.py`
- `src/freefall/config.py`
- `src/freefall/providers/gemini_live.py`
- `src/freefall/providers/vercel.py`
- `src/freefall/providers/openai_responses.py`
- `src/freefall/providers/openrouter.py`
- `src/freefall/providers/openai_compatible.py`
- `src/freefall/providers/fake.py`

_Importance: 3 · Confidence: 1_
