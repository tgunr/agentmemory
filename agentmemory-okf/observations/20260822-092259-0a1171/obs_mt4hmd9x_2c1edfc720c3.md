---
type: Error
title: Skill creation rejected: description 148 chars exceeds 60-char budget
description: skill_manage create for "nous-inference-api" failed validation
resource: agentmemory://observation/obs_mt4hmd9x_2c1edfc720c3
tags: ["skill creation validation", "description length budget", "Nous Inference API", "Cloudflare error 1010", "User-Agent workaround", "reasoning_effort", "include_reasoning", "Bearer token auth", "error"]
timestamp: 2026-08-22T14:42:39.666106+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

The agent attempted to create a new skill documenting direct programmatic access to the Nous Inference API, including the cached-token auth flow, the Cloudflare 1010 browser-UA workaround, and the Hy3 content:null reasoning gotcha. The create call was rejected because the YAML description was 148 characters, over the 60-character system-prompt budget that keeps the skill index routable. The skill must be re-created with a single-sentence, trigger-first description under 60 chars ending in a period, with all detail moved into the body.

## Facts
- skill_manage action=create, category=autonomous-ai-agents, name=nous-inference-api returned success:false
- Error: "Description is 148 chars — new skills must fit the 60-char system-prompt budget (one sentence, trigger first, ends with a period). The skill index truncates longer descriptions to 57 chars + '...', destroying the routing signal. Move detail into the skill body."
- The submitted YAML frontmatter description was: "Programmatically call the Nous Inference API: auth via cached token, the Cloudflare 1010 UA workaround, and the Hy3 reasoning response-shape gotcha."
- Skill body documented: reading access_token from ~/.hermes/shared/nous_auth.json; Bearer auth to https://inference-api.nousresearch.com/v1/chat/completions
- Pitfall 1: bare urllib/Python UA gets HTTP 403 Cloudflare error code 1010 even with valid token; fix is a browser User-Agent header; /v1/models works without auth or UA workaround
- Pitfall 2: tencent/hy3:free returns content: null when include_reasoning: true with a reasoning_effort triggering the chain; safe cross-model harness uses reasoning_effort: "none" and omits include_reasoning
- Free models identified via GET /v1/models where pricing.prompt == 0.0 and pricing.completion == 0.0
- Referenced support files: scripts/nous_free_benchmark.py and references/nous-free-models.md (catalog snapshot 2026-08-22; hy3:free beat upstage/solar-pro4:free)

## Concepts
- skill creation validation
- description length budget
- Nous Inference API
- Cloudflare error 1010
- User-Agent workaround
- reasoning_effort
- include_reasoning
- Bearer token auth
- free model catalog

## Files
- `~/.hermes/shared/nous_auth.json`
- `scripts/nous_free_benchmark.py`
- `references/nous-free-models.md`

_Importance: 5 · Confidence: 1_
