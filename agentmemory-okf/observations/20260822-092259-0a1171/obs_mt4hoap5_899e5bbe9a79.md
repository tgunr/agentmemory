---
type: discovery
title: Nous Inference API skill: auth, WAF UA fix, Hy3 content:null trap
description: Loaded skill nous-inference-api v1.0.0 describing direct Nous Research Inference API usage
resource: agentmemory://observation/obs_mt4hoap5_899e5bbe9a79
tags: ["Nous Research Inference API", "Cloudflare WAF code 1010", "User-Agent header workaround", "reasoning_effort", "tencent/hy3:free", "free model benchmark harness", "OpenAI-compatible chat completions", "auth token caching", "discovery"]
timestamp: 2026-08-22T14:44:09.638120+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

The agent loaded the nous-inference-api skill to understand programmatic access to the Nous Research Inference API. The skill captures two live-session failures: Cloudflare WAF code 1010 fixed by a browser User-Agent, and Hy3 returning content:null under reasoning flags fixed by disabling reasoning. These gotchas make the skill useful for benchmarking free models directly from scripts.

## Facts
- Nous auth token cached at ~/.hermes/shared/nous_auth.json under key "access_token", sent as Authorization: Bearer token
- Bare urllib/script requests (default Python UA) get HTTP 403 error code 1010 from the Nous WAF even with a valid token; fix is to send a normal browser User-Agent header such as Safari 17 on macOS
- GET https://inference-api.nousresearch.com/v1/models works without auth and without the UA workaround; only chat completions are WAF-gated
- tencent/hy3:free returns content: null when include_reasoning:true plus reasoning_effort low (chain triggers reasoning); fix is reasoning_effort:"none" and not setting include_reasoning
- Other free models upstage/solar-pro4:free and stealth/ox-alpha handle include_reasoning:true fine; safe cross-model harness is reasoning_effort:"none" and never include_reasoning
- Chat completions endpoint is POST https://inference-api.nousresearch.com/v1/chat/completions; success parsed from choices[0].message.content non-empty string; body includes model, messages, max_tokens, reasoning_effort
- Support: scripts/nous_free_benchmark.py ready-to-run 3-model benchmark harness; references/nous-free-models.md holds 2026-08-22 free-model catalog snapshot where tencent/hy3:free beat upstage/solar-pro4:free on reasoning and domain tasks

## Concepts
- Nous Research Inference API
- Cloudflare WAF code 1010
- User-Agent header workaround
- reasoning_effort
- tencent/hy3:free
- free model benchmark harness
- OpenAI-compatible chat completions
- auth token caching

## Files
- `autonomous-ai-agents/nous-inference-api/SKILL.md`
- `autonomous-ai-agents/nous-inference-api/scripts/nous_free_benchmark.py`
- `autonomous-ai-agents/nous-inference-api/references/nous-free-models.md`

_Importance: 5 · Confidence: 1_
