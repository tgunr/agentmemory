---
type: file_edit
title: Patched hermes-service-debugging skill with LLM latency root cause analysis
description: skill_manage patch added diagnosis section 43 to SKILL.md
resource: agentmemory://observation/obs_mrtoxxpo_6a511eb7c2bd
tags: ["LLM model latency", "circuit breaker", "OPENAI_MODEL configuration", "viewer proxy timeout", "memory consolidation", "skill documentation", "file_edit"]
timestamp: 2026-07-20T20:42:26.401821+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 6
confidence: 1
---
# Summary

The skill_manage tool patched the hermes-service-debugging skill documentation to add a detailed root-cause analysis for empty Layer 2 memory (#42). The patch explains how slow LLM model calls (~20s) exceed the viewer's 10s proxy timeout, trip per-provider circuit breakers, and cause all LLM-backed extraction to no-op, with specific model benchmarks and remediation steps.

## Facts
- Patched SKILL.md in skill 'hermes-service-debugging' (1 replacement)
- Added section 43: real root cause of #42 is LLM model latency + invalid OPENAI_MODEL
- Viewer proxy aborts at 10s in src/viewer/server.ts:442 (hard-coded setTimeout abort)
- Per-provider CircuitBreaker trips for mem::consolidate-pipeline; mem::summarize breaker separate
- OPENAI_MODEL=qwen3:latest is INVALID at Kilo; valid ids: qwen3-max, qwen/qwen3-coder
- Fix: set fast valid model (gpt-4o-mini ~3.3s, gemini-2.5-flash ~5.3s, qwen/qwen3-coder ~8.0s), raise viewer cap to ~120000, set AGENTMEMORY_LLM_TIMEOUT_MS=120000
- Reference doc: references/llm-timeout-model-diagnosis.md

## Concepts
- LLM model latency
- circuit breaker
- OPENAI_MODEL configuration
- viewer proxy timeout
- memory consolidation
- skill documentation

## Files
- `SKILL.md`

_Importance: 6 · Confidence: 1_
