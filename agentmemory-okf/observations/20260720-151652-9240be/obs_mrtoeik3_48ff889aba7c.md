---
type: discovery
title: Hermes service debugging: derived memory tiers empty
description: Skill: hermes-service-debugging explains Layer 2 derive failures
resource: agentmemory://observation/obs_mrtoeik3_48ff889aba7c
tags: ["agent memory derive pipeline", "circuit breaker", "viewer proxy timeout", "mem::consolidate-pipeline", "derived memory tiers", "discovery"]
timestamp: 2026-07-20T20:27:20.304622+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 6
confidence: 1
---
# Summary

The agent viewed the hermes-service-debugging skill which documents why every derived memory tier remains empty despite Layer 1 capture working. The skill identifies two live failure modes: unshared circuit breakers between summarize and consolidate-pipeline, and a 10-second viewer proxy timeout that masks real LLM errors. It provides gating conditions for each derived tier and a direct REST debug command to bypass the viewer proxy.

## Facts
- Layer 1 capture (observe/compress/summarize) works and writes mem:obs:* and mem:summaries
- Semantic facts need >=5 summaries and successful LLM call via mem::consolidate-pipeline tier semantic
- Lessons never auto-save; only explicit mem::lesson-save creates them
- Crystals require >=1 done/cancelled action; mem::auto-crystallize is not on any boot timer
- Actions are never auto-created from observations; explicit mem::action-create only
- Procedural needs >=2 recurring patterns with frequency>=2
- Insights via mem::reflect needs semantic/lessons/crystals to cluster
- Failure mode A: summarize and consolidate-pipeline each create fresh ResilientProvider/CircuitBreaker; breakers are not shared
- Failure mode B: viewer proxy at src/viewer/server.ts:442 caps calls at 10 seconds, returning 504 upstream timeout
- Circuit breaker auto-recovers: open to half-open after recoveryTimeoutMs (default 30s) to closed on success
- Direct REST debug bypasses viewer: curl http://127.0.0.1:3111/agentmemory/consolidate-pipeline with Bearer secret

## Concepts
- agent memory derive pipeline
- circuit breaker
- viewer proxy timeout
- mem::consolidate-pipeline
- derived memory tiers

## Files
- `references/derived-memory-empty.md`
- `src/viewer/server.ts`

_Importance: 6 · Confidence: 1_
