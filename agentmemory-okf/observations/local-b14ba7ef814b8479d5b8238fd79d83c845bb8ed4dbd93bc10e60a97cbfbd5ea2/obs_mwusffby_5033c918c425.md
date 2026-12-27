---
type: Search
title: Kilo small model compression constraints found
description: Search in /Users/davec/.hermes for kilo-auto/small compression guidance
resource: agentmemory://observation/obs_mwusffby_5033c918c425
tags: ["compaction engine", "fast-jev", "Kilo API model IDs", "circuit breaker", "compression XML parsing", "AgentMemory", "search"]
timestamp: 2026-11-24T14:26:19.102084+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 7
confidence: 1
---
# Summary

A search for kilo-auto/small compression guidance found that the model is cheap and sometimes used for summary engines, but it is explicitly unsuitable for AgentMemory compression due to XML parse failures. It also documented critical Kilo model ID formatting and circuit breaker behavior that can break all compression if misconfigured.

## Facts
- Search returned 5 matches across Hermes memory and skill files about kilo-auto/small and compression.
- /Users/davec/.hermes/memories/MEMORY.md line 31 documents compaction engine fast-jev (prune-only, TYPESAFE jev-latest, about $0.006 plus 1.4s per compaction, 25K state cap); JEV makes no auxiliary LLM call and its trigger is capped by auxiliary.compression.context_length (262144 to 262K, while JEV own 0.5x is 500K and needs at least 500K).
- The same line lists summary engine options on 1M windows: google/gemini-3.6-flash (1.05M, $0.375/$1.875 per 1M tokens) and kilo-auto/small (262K, $0.05/$0.40 per 1M tokens).
- /Users/davec/.hermes/skills/agent-memory-infrastructure/SKILL.md line 39 warns that Kilo model IDs do not carry the kilo/ prefix; use kilo-auto/small, not kilo/kilo-auto/small. The wrong prefix returns a 404 from the Kilo API, trips the circuit breaker, and causes every subsequent compression to fail with circuit_breaker_open even after config correction; restart the service to reset the circuit breaker.
- The same skill line 40 states kilo-auto/balanced does not exist (404); kilo-auto/efficient exists but is BYOK-blocked by subscription tier; kilo-auto/small works on paid tier and produces valid XML; kilo-auto/free works on free tier. It recommends using GET https://api.kilo.ai/api/gateway/v1/models with the Kilo JWT to list valid model IDs before configuring.
- /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md line 642 identifies kilo-auto/small as cheapest paid model at $0.05 input and $0.40 output per 1M tokens with API key only and no paid-account auth, but says do not use it for compression because upstream small models emit output that AgentMemory compression XML parser rejects as Failed to parse compression XML in /tmp/agentmemory.stderr.log, so every compression fails even though gateway connection is fine.
- Line 662 repeats that kilo-auto/small causes Failed to parse compression XML because upstream small models do not emit the structured XML AgentMemory compression parser expects; do not use it for compression.

## Concepts
- compaction engine
- fast-jev
- Kilo API model IDs
- circuit breaker
- compression XML parsing
- AgentMemory

## Files
- `/Users/davec/.hermes/memories/MEMORY.md`
- `/Users/davec/.hermes/skills/agent-memory-infrastructure/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`
- `/tmp/agentmemory.stderr.log`

_Importance: 7 · Confidence: 1_
