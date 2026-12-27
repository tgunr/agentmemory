---
type: FileRead
title: Consolidation pipeline source read
description: /Volumes/AI/agentmemory/src/functions/consolidation-pipeline.ts
resource: agentmemory://observation/obs_mrto1vhw_12b58bb8dae5
tags: ["Memory consolidation pipeline", "Semantic/procedural memory tiers", "Memory decay function", "LLM provider integration", "fileread"]
timestamp: 2026-07-20T20:17:30.543341+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

The agent read the consolidation pipeline TypeScript module. It shows how semantic and procedural memory tiers are consolidated: session summaries are merged via LLM prompts, facts are parsed from tagged LLM responses, memory strength decays over time, and the feature is gated by configuration and available LLM provider credentials.

## Facts
- Implements registerConsolidationPipelineFunction registering mem::consolidate-pipeline
- applyDecay reduces memory strength by 0.9 per decay period, flooring at 0.1
- Semantic tier requires at least 5 session summaries and merges up to 20 recent ones
- Facts extracted from LLM responses using regex matching <fact confidence="...">...</fact> tags
- Default confidence is 0.5 when parsing fails; existing facts increment accessCount and refresh timestamps
- Procedural tier reads KV.sessions and extracts procedural memories via LLM prompts
- Consolidation is gated by isConsolidationEnabled() and CONSOLIDATION_ENABLED env or LLM provider keys
- Supported providers include ANTHROPIC_API_KEY, OPENAI_API_KEY, OPENROUTER_API_KEY, GEMINI_API_KEY, GOOGLE_API_KEY, MINIMAX_API_KEY, OPENAI_BASE_URL

## Concepts
- Memory consolidation pipeline
- Semantic/procedural memory tiers
- Memory decay function
- LLM provider integration

## Files
- `/Volumes/AI/agentmemory/src/functions/consolidation-pipeline.ts`

_Importance: 3 · Confidence: 1_
