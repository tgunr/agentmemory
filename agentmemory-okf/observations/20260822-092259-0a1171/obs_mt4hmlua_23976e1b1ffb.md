---
type: Error
title: Skill creation failed: description exceeds 60-char budget
description: skill_manage create for "nous-inference-api" rejected by validator
resource: agentmemory://observation/obs_mt4hmlua_23976e1b1ffb
tags: ["Nous Inference API", "skill_manage validation", "skill description budget", "Cloudflare error 1010", "User-Agent header workaround", "reasoning_effort", "include_reasoning", "content: null trap", "error"]
timestamp: 2026-08-22T14:42:50.764125+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

The agent tried to create a new skill documenting direct programmatic access to the Nous Inference API, including the cached-token auth path, the Cloudflare 1010 browser User-Agent workaround, and the Hy3 content:null reasoning_effort trap. The write was rejected because the 125-character description exceeded the 60-character system-prompt routing budget. The skill content itself is complete and should be retried with a short trigger-first description such as "Call Nous Inference API directly; avoid CF 1010 and Hy3 nulls."

## Facts
- Action: skill_manage create, category "autonomous-ai-agents", name "nous-inference-api", version 1.0.0, license MIT, author "Hermes Agent"
- Failure: description was 125 chars; new skills must fit a 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates longer descriptions to 57 chars + '...', destroying the routing signal; detail must move into the skill body
- Skill content documents direct programmatic use of the Nous Research Inference API rather than via chat UI; pairs with existing skill "model-selection-routing"
- Auth: token cached at ~/.hermes/shared/nous_auth.json under key "access_token", sent as Authorization: Bearer <access_token>
- Pitfall 1 — Cloudflare error code 1010: bare urllib/script requests get HTTP 403 even with a valid token; fix is a normal browser User-Agent header (e.g. Safari 17 macOS UA); /v1/models catalog works without auth and without the UA workaround, only chat completions are WAF-gated
- Pitfall 2 — tencent/hy3:free returns content: null when include_reasoning: true is combined with a reasoning_effort that triggers the chain (e.g. "low"); answer lands in reasoning/reasoning_details; safe cross-model setting is reasoning_effort: "none" and never setting include_reasoning
- upstage/solar-pro4:free and stealth/ox-alpha tolerate include_reasoning: true with content populated
- Endpoint: POST https://inference-api.nousresearch.com/v1/chat/completions; body fields model, messages, max_tokens 400, reasoning_effort "none"; parse choices[0].message.content
- Model listing: GET https://inference-api.nousresearch.com/v1/models (no auth); free models have pricing.prompt == 0.0 and pricing.completion == 0.0; entries expose context_length, architecture.input_modalities, supported_parameters, reasoning
- Support files referenced: scripts/nous_free_benchmark.py (3-model benchmark harness) and references/nous-free-models.md (catalog snapshot 2026-08-22, empirical result that tencent/hy3:free beat upstage/solar-pro4:free on reasoning + domain tasks)

## Concepts
- Nous Inference API
- skill_manage validation
- skill description budget
- Cloudflare error 1010
- User-Agent header workaround
- reasoning_effort
- include_reasoning
- content: null trap
- model catalog enumeration
- free model benchmarking

## Files
- `~/.hermes/shared/nous_auth.json`
- `scripts/nous_free_benchmark.py`
- `references/nous-free-models.md`

_Importance: 5 · Confidence: 1_
