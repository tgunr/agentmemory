---
type: file_write
title: Documented derived-memory-empty debugging reference
description: skill_manage write_file for hermes-service-debugging
resource: agentmemory://observation/obs_mrtoe5dw_41fa547313e8
tags: ["agentmemory pipeline", "circuit breaker", "consolidate-pipeline", "derived memory tiers", "file_write"]
timestamp: 2026-07-20T20:27:03.231839+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A debugging reference document was written to the hermes-service-debugging skill explaining why derived memory tiers (semantic, lessons, crystals, actions, procedural, insights) remain empty despite sessions and summaries existing. It documents Layer 1 vs Layer 2 architecture, gating requirements per tier, and two live failure modes: the per-provider LLM circuit breaker being open/flapping, and the viewer proxy capping calls at 10 seconds causing upstream timeouts that mask real errors.

## Facts
- File written: references/derived-memory-empty.md in skill hermes-service-debugging
- Full path: /Users/davec/.hermes/profiles/ai/skills/hermes-service-debugging/references/derived-memory-empty.md
- Document covers agentmemory pipeline Layer 2 derivation tiers and two failure modes: open circuit breaker and viewer proxy 10s timeout
- REST port 3111 requires Bearer auth; viewer port 3113 proxies with 10s abort causing 504s
- Consolidation interval default 7.2e6 ms; semantic tier needs >=5 summaries

## Concepts
- agentmemory pipeline
- circuit breaker
- consolidate-pipeline
- derived memory tiers

## Files
- `/Users/davec/.hermes/profiles/ai/skills/hermes-service-debugging/references/derived-memory-empty.md`

_Importance: 5 · Confidence: 1_
