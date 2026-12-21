---
type: Error
title: Skill creation rejected: description exceeds 60-char limit
description: nous-inference-api skill in autonomous-ai-agents category
resource: agentmemory://observation/obs_mt4hmycl_0ff53ef34745
tags: ["skill management", "description length constraint", "Nous Inference API", "Cloudflare WAF 1010", "Hy3 content null", "reasoning_effort", "error"]
timestamp: 2026-08-22T14:43:06.977509+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the "nous-inference-api" skill because its description field was 65 characters, exceeding the 60-character system-prompt budget. The system truncates over-length descriptions to 57 characters plus ellipsis, which would destroy the routing signal needed for skill selection. The skill body contains critical Nous Inference API details: auth via ~/.hermes/shared/nous_auth.json, Cloudflare WAF 1010 bypass via browser User-Agent, and the Hy3 model content:null trap requiring reasoning_effort: "none" without include_reasoning.

## Facts
- skill_manage create action failed for skill "nous-inference-api"
- Description "Call Nous Inference API: auth, WAF UA fix, Hy3 content:null trap." is 65 chars, exceeding 60-char system-prompt budget
- System truncates long descriptions to 57 chars + "...", destroying routing signal
- Auth token cached at ~/.hermes/shared/nous_auth.json (key: access_token)
- Cloudflare WAF code 1010 blocks default Python UA; requires browser User-Agent header
- tencent/hy3:free returns content:null with include_reasoning:true and reasoning_effort other than "none"
- Safe cross-model harness: reasoning_effort: "none", never include_reasoning
- Support files referenced: scripts/nous_free_benchmark.py, references/nous-free-models.md

## Concepts
- skill management
- description length constraint
- Nous Inference API
- Cloudflare WAF 1010
- Hy3 content null
- reasoning_effort

_Importance: 5 · Confidence: 1_
