---
type: Observation
title: Created Nous Inference API skill with auth and WAF pitfalls
description: Skill creation via skill_manage in category autonomous-ai-agents
resource: agentmemory://observation/obs_mt4hn6y4_88ca1626c2b2
tags: ["Nous Inference API", "Cloudflare WAF code 1010 browser User-Agent", "reasoning_effort none vs include_reasoning", "free model catalog benchmark", "Hermes skill authoring and lint", "observation"]
timestamp: 2026-08-22T14:43:18.121354+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 6
confidence: 1
---
# Summary

A Nous Inference API skill was created to document programmatic access: auth token location, the Cloudflare 1010 browser-UA workaround, and the Hy3 content:null reasoning trap discovered in a live session. The skill includes a benchmark harness workflow and free-model catalog notes. Advisory lint warnings remain for missing metadata, a When to Use section, and a dangling reference file that must be added or removed.

## Facts
- Skill 'nous-inference-api' v1.0.0 created successfully at autonomous-ai-agents/nous-inference-api; full file at /Users/davec/.hermes/skills/autonomous-ai-agents/nous-inference-api/SKILL.md
- Nous auth token cached at ~/.hermes/shared/nous_auth.json under key access_token, sent as Authorization: Bearer header
- Cloudflare WAF code 1010 (bad browser signature) returns HTTP 403 on bare urllib/default Python UA; fix is sending a browser User-Agent (e.g. Safari/605.1.15 string)
- GET https://inference-api.nousresearch.com/v1/models works without auth or UA workaround; only chat completions are WAF-gated
- tencent/hy3:free returns content: null when include_reasoning and reasoning_effort are set; use reasoning_effort: 'none' and omit include_reasoning to get text in content
- Other free models (upstage/solar-pro4:free, stealth/ox-alpha) tolerate include_reasoning: true with content populated; safe cross-model harness uses reasoning_effort: 'none' only
- POST https://inference-api.nousresearch.com/v1/chat/completions with model, messages, max_tokens 400, reasoning_effort none; success parses choices[0].message.content
- Skill references support files scripts/nous_free_benchmark.py and references/nous-free-models.md (catalog snapshot 2026-08-22, hy3:free beat solar-pro4:free on reasoning/domain tasks); these files do not exist yet
- Lint warnings: missing metadata.hermes.tags/related_skills, no '## When to Use' section, dangling reference to references/nous-free-models.md (advisory, fixable via skill_manage patch)

## Concepts
- Nous Inference API
- Cloudflare WAF code 1010 browser User-Agent
- reasoning_effort none vs include_reasoning
- free model catalog benchmark
- Hermes skill authoring and lint

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/nous-inference-api/SKILL.md`
- `autonomous-ai-agents/nous-inference-api`

_Importance: 6 · Confidence: 1_
