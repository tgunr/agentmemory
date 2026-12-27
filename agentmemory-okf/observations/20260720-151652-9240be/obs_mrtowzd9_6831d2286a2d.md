---
type: Error
title: skill_manage patch refused: SKILL.md not loaded
description: Attempted to patch hermes-service-debugging SKILL.md with LLM timeout/model diagnosis
resource: agentmemory://observation/obs_mrtowzd9_6831d2286a2d
tags: ["LLM model latency diagnosis", "CircuitBreaker", "viewer proxy timeout", "OPENAI_MODEL configuration", "skill_manage read-before-write", "error"]
timestamp: 2026-07-20T20:41:41.895768+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

Attempted to patch the hermes-service-debugging skill documentation with pitfall #43 about LLM timeout and invalid model diagnosis, but the skill_manage tool refused because SKILL.md content was not pre-loaded in this review turn. The patch describes root cause analysis: slow model (~20s/call) triggers viewer proxy 10s abort at src/viewer/server.ts:442, causing 504 and tripping per-provider CircuitBreaker for mem::consolidate-pipeline. OPENAI_MODEL=qwen3:latest is invalid at Kilo. Fix requires loading SKILL.md first via skill_view, then rewriting.

## Facts
- skill_manage action=patch on skill 'hermes-service-debugging' was refused
- Reason: current SKILL.md content not loaded in this review turn (_read_before_write_required)
- Required next step: call skill_view(name) for SKILL.md, then retry write with returned content
- Patch content documented pitfall #43: LLM model latency (~20s/call) + invalid OPENAI_MODEL causing Layer 2 empty
- Viewer proxy hard-coded 10s abort at src/viewer/server.ts:442 causes 504 upstream timeout
- CircuitBreaker per-provider: mem::summarize and mem::consolidate-pipeline have separate breakers
- OPENAI_MODEL=qwen3:latest is invalid at Kilo (error 400: not a valid model ID)
- Valid qwen3 IDs: qwen3-max, qwen/qwen3-coder
- Recommended fix: set fast valid model (gpt-4o-mini ~3.3s, gemini-2.5-flash ~5.3s, qwen/qwen3-coder ~8.0s), raise viewer cap to ~120000, set AGENTMEMORY_LLM_TIMEOUT_MS=120000, restart
- Diagnosis reference: references/llm-timeout-model-diagnosis.md

## Concepts
- LLM model latency diagnosis
- CircuitBreaker
- viewer proxy timeout
- OPENAI_MODEL configuration
- skill_manage read-before-write

## Files
- `src/viewer/server.ts:442`
- `references/llm-timeout-model-diagnosis.md`
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
