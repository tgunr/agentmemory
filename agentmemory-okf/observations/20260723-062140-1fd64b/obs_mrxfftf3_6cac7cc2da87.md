---
type: file_edit
title: Patched SKILL.md replacing note #42 with new notes #44 and #45
description: hermes-service-debugging skill documentation update
resource: agentmemory://observation/obs_mrxfftf3_6cac7cc2da87
tags: ["skill documentation", "service debugging", "service debugging troubleshooting", "REST API vs viewer proxy", "LLM model diagnosis", "circuit breaker", "file_edit"]
timestamp: 2026-07-23T11:27:29.182476+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 5
confidence: 1
---
# Summary

Updated the hermes-service-debugging skill by replacing an older deep-dive note with two refined, renumbered notes. The new content captures practical debugging guidance about viewer vs REST port behavior and LLM-model-related compress failures, making the skill more accurate and actionable.

## Facts
- Replaced old note #42 (LLM model latency + invalid OPENAI_MODEL diagnosis) with two new notes #44 and #45
- Note #44: viewer port 3113 returns HTML shell, not JSON; bare curl to :3113 gives misleading HTML/401
- Note #44: must drive API calls against REST port 3111 with Bearer secret header
- Note #44: references viewer-dashboard-stuck-at-zero.md for token-savings formula trap
- Note #45: compress failures often due to bad LLM output, not engine bug — invalid model id, stale OPENAI_MODEL after boot, or slow models tripping circuit breaker
- Note #45: recommends verifying model via chat/completions curl within ~30s, then clean restart and re-run against REST 3111
- Patch succeeded with 1 replacement

## Concepts
- skill documentation
- service debugging
- service debugging troubleshooting
- REST API vs viewer proxy
- LLM model diagnosis
- circuit breaker

## Files
- `SKILL.md`
- `references/viewer-dashboard-stuck-at-zero.md`
- `references/llm-timeout-model-diagnosis.md`

_Importance: 5 · Confidence: 1_
