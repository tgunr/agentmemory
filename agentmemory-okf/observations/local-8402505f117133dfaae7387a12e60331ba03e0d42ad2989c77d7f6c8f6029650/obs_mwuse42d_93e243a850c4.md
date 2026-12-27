---
type: file_edit
title: Kilo model ID documentation updated in agent-memory-infrastructure
description: skill_manage patch replaced kilo-auto/efficient guidance with kilo-auto/small and kilo-auto/free
resource: agentmemory://observation/obs_mwuse42d_93e243a850c4
tags: ["Kilo API model IDs", "circuit breaker", "documentation patch", "Kilo モデルID", "file_edit"]
timestamp: 2026-11-24T14:25:17.845328+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A skill_manage patch updated the agent-memory-infrastructure documentation to correct Kilo gateway model ID guidance. The previous recommendation of kilo-auto/efficient was replaced because it is BYOK-blocked; kilo-auto/small and kilo-auto/free are now listed as working options. The update also reinforces that model IDs lack the kilo/ prefix and that a circuit breaker trip requires a service restart to clear.

## Facts
- Patch applied to agent-memory-infrastructure skill via skill_manage tool; operation count 1, success true
- Old guidance recommended kilo-auto/efficient for compression; new guidance says kilo-auto/efficient is BYOK-blocked and kilo-auto/balanced does not exist
- Valid working models: kilo-auto/small (paid tier, valid XML) and kilo-auto/free (free tier)
- Kilo model IDs must not carry the kilo/ prefix; wrong prefix causes 404, trips circuit breaker, and fails with circuit_breaker_open
- Circuit breaker requires service restart to reset, not just editing .env
- Valid model IDs can be listed via GET https://api.kilo.ai/api/gateway/v1/models with Kilo JWT

## Concepts
- Kilo API model IDs
- circuit breaker
- documentation patch
- Kilo モデルID

## Files
- `agent-memory-infrastructure`

_Importance: 5 · Confidence: 1_
