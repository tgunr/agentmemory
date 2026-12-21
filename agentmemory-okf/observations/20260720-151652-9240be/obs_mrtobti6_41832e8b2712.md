---
type: CommandRun
title: AgentMemory semantic consolidation returns circuit_breaker_open
description: POST to localhost:3111/agentmemory/consolidate-pipeline with tier=semantic
resource: agentmemory://observation/obs_mrtobti6_41832e8b2712
tags: ["circuit breaker", "semantic consolidation", "AgentMemory API", "commandrun"]
timestamp: 2026-07-20T20:25:14.522755+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A terminal command authenticated against the local AgentMemory API and triggered the semantic consolidation pipeline. The pipeline returned a circuit_breaker_open error for the semantic tier, and the subsequent semantic scope query returned no entries, indicating consolidation did not produce results due to the open circuit breaker.

## Facts
- Secret loaded from /Users/davec/.agentmemory/.env via AGENTMEMORY_SECRET
- POST /agentmemory/consolidate-pipeline with {"tier":"semantic","force":true} returned {"results":{"semantic":{"error":"circuit_breaker_open"}},"success":true}
- GET /agentmemory/semantic?limit=5 returned empty array {"semantic":[]}
- Service running at http://127.0.0.1:3111

## Concepts
- circuit breaker
- semantic consolidation
- AgentMemory API

## Files
- `/Users/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
