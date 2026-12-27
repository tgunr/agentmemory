---
type: CommandRun
title: Checked agentmemory config flags and health endpoints
description: Local agentmemory service at 127.0.0.1:3111
resource: agentmemory://observation/obs_mrtomsb2_4d368ff1dc4c
tags: ["agentmemory", "service health", "config flags", "knowledge graph extraction", "memory compression metrics", "commandrun"]
timestamp: 2026-07-20T20:33:46.186403+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

The command verified the local agentmemory service is connected and healthy, with graph extraction enabled. Compression has a notable failure count, while summarization is fully successful but both operations have high average latency.

## Facts
- Queried /agentmemory/config/flags and /agentmemory/health using the bearer secret from /Users/davec/.agentmemory/.env.
- config/flags reports embeddingProvider "embeddings".
- GRAPH_EXTRACTION_ENABLED is enabled (true) despite default false and needsLlm true.
- health reports circuit breaker closed, no alerts, connectionState connected, and KV latency 1.07ms.
- mem::compress metrics: 2275 total calls, 1965 successes, 310 failures, 20893.07ms average latency, quality 96.
- mem::summarize metrics: 60 total calls, 60 successes, 21846.78ms average latency, quality 90.75.

## Concepts
- agentmemory
- service health
- config flags
- knowledge graph extraction
- memory compression metrics

## Files
- `/Users/davec/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
