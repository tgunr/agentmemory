---
type: Error
title: Skill creation failed: description exceeded 60-char budget
description: skill_manage create for "nous-inference-api" rejected by validation
resource: agentmemory://observation/obs_mt4hm123_c5c9cf770a3c
tags: ["skill creation validation", "frontmatter description budget", "Nous Inference API", "Cloudflare error 1010", "User-Agent workaround", "reasoning_effort", "Bearer token auth", "error"]
timestamp: 2026-08-22T14:42:23.831772+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 6
confidence: 1
---
# Summary

The agent attempted to create a new skill "nous-inference-api" documenting programmatic access to the Nous Research Inference API, including auth token caching, the Cloudflare 1010 WAF User-Agent workaround, and the tencent/hy3 reasoning content:null pitfall. The tool rejected the create because the frontmatter description was 275 chars, exceeding the 60-char system-prompt budget. The description must be rewritten as a short trigger-first sentence with details moved into the body before retrying.

## Facts
- skill_manage action=create, name="nous-inference-api", category="autonomous-ai-agents" failed with success: false
- Error: description was 275 chars; new skills must fit a 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates descriptions longer than 57 chars + "..." which destroys routing signal
- Remediation: shorten the frontmatter description and move detail into the skill body
- Skill content documents Nous Research Inference API: token cached at ~/.hermes/shared/nous_auth.json (key access_token), Bearer auth
- Pitfall 1: bare Python UA gets HTTP 403 Cloudflare error code 1010; fix by sending a browser User-Agent header
- Pitfall 2: tencent/hy3:free returns content: null when include_reasoning: true + reasoning_effort set; use reasoning_effort "none" and omit include_reasoning
- GET /v1/models requires no auth and no UA workaround; free models have pricing.prompt == 0.0 and pricing.completion == 0.0
- Content references support files scripts/nous_free_benchmark.py and references/nous-free-models.md

## Concepts
- skill creation validation
- frontmatter description budget
- Nous Inference API
- Cloudflare error 1010
- User-Agent workaround
- reasoning_effort
- Bearer token auth

## Files
- `~/.hermes/shared/nous_auth.json`
- `scripts/nous_free_benchmark.py`
- `references/nous-free-models.md`

_Importance: 6 · Confidence: 1_
