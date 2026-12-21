---
type: CommandRun
title: Queried SubQ API model list via curl
description: terminal command listing available models from https://api.subq.ai/v1/models
resource: agentmemory://observation/obs_mxms5k4b_0de5bfa3b55b
tags: ["API model listing", "curl REST request", "SubQ API", "commandrun"]
timestamp: 2026-12-14T04:36:11.675595+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 2
confidence: 1
---
# Summary

A terminal command queried the SubQ API models endpoint using an API key stored in ~/.hermes/.env. The response listed seven model identifiers, none of which had pricing, cost, or context length data populated. The command completed successfully with exit code 0 in 360ms.

## Facts
- Command used curl with Bearer token from ~/.hermes/.env SUBQ_API_KEY to fetch https://api.subq.ai/v1/models
- Seven models returned: subq-savant-1.4, subq-savant-latest, subq-snap-1.1, subq-snap-1.2, subq-snap-latest, subq-snap-1.3, subq-snap-preview
- All models returned None for pricing/cost/context_length fields
- Exit code 0, status ok, duration 360ms, no error

## Concepts
- API model listing
- curl REST request
- SubQ API

## Files
- `~/.hermes/.env`

_Importance: 2 · Confidence: 1_
