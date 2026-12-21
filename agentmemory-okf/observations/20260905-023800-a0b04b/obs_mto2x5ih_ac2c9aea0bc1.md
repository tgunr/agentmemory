---
type: discovery
title: nous-inference-api skill documentation retrieved
description: Skill view for direct programmatic access to Nous Research Inference API
resource: agentmemory://observation/obs_mto2x5ih_ac2c9aea0bc1
tags: ["nous inference API", "API authentication", "Cloudflare WAF", "user agent bypass", "reasoning effort", "LLM benchmarking", "nous-inference-api", "discovery"]
timestamp: 2026-09-05T07:46:32.101293+00:00
source: agentmemory
session_id: 20260905_023800_a0b04b
importance: 6
confidence: 1
---
# Summary

Retrieved the nous-inference-api skill documentation describing how to call the Nous Research Inference API directly from scripts. The doc captures two live-session pitfalls: Cloudflare WAF 1010 requiring a browser User-Agent for chat completions, and tencent/hy3:free returning content:null under reasoning flags, fixable by using reasoning_effort:none without include_reasoning. It also lists the unauthenticated models catalog endpoint and references benchmark scripts.

## Facts
- Skill name: nous-inference-api, version 1.0.0, author Hermes Agent, license MIT
- Auth token cached at ~/.hermes/shared/nous_auth.json under key access_token
- Chat completions endpoint: POST https://inference-api.nousresearch.com/v1/chat/completions requires Authorization Bearer token and browser User-Agent header
- Cloudflare WAF code 1010 (HTTP 403) blocks bare urllib/script requests without browser UA; /v1/models catalog endpoint works without auth or UA workaround
- tencent/hy3:free returns content:null when include_reasoning:true and reasoning_effort triggers chain; fix is reasoning_effort:none without include_reasoning
- Safe cross-model harness: always use reasoning_effort:none, never include_reasoning
- Models endpoint GET https://inference-api.nousresearch.com/v1/models lists free models where pricing.prompt==0.0 and pricing.completion==0.0
- Support files: scripts/nous_free_benchmark.py and references/nous-free-models.md
- Skill path: autonomous-ai-agents/nous-inference-api/SKILL.md, skill_dir /Users/davec/.hermes/skills/autonomous-ai-agents/nous-inference-api

## Concepts
- nous inference API
- API authentication
- Cloudflare WAF
- user agent bypass
- reasoning effort
- LLM benchmarking
- nous-inference-api

## Files
- `autonomous-ai-agents/nous-inference-api/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/nous-inference-api`
- `scripts/nous_free_benchmark.py`
- `references/nous-free-models.md`

_Importance: 6 · Confidence: 1_
