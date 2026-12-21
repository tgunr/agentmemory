---
type: CommandRun
title: Kilo API model endpoint probes
description: Testing Kilo gateway model endpoints for BoltAI compatibility
resource: agentmemory://observation/obs_mwjid0ye_e7381bf4ceff
tags: ["Kilo AI gateway", "API endpoint discovery", "model metadata", "HTTP status probing", "BoltAI", "commandrun"]
timestamp: 2026-11-16T16:59:03.056318+00:00
source: agentmemory
session_id: local-63bd570472d7430dec4c581f71cae3d0df384a8d17f2f6bf3a098d733b1fba30
importance: 4
confidence: 1
---
# Summary

Terminal probes compared Kilo AI gateway model-list endpoints on a new host and two old host variants. Both old and new paths returned HTTP 200, but only the new-host and old /v1 bodies were captured; the no-/v1 response body was not checked, so schema and authentication behavior remain unverified.

## Facts
- curl https://ai-gateway.kilo.ai/api/v1/models returned HTTP 200 and a JSON model list; the first model is id kilo-auto/efficient, name Auto Efficient, context_length 1000000, and max_completion_tokens 65536.
- Pricing for that first model was prompt and completion -1, with request, image, web_search, and internal_reasoning all 0; supported_parameters began with max_tokens, temperature, and tools before output truncation.
- curl https://api.kilo.ai/api/gateway/v1/models returned HTTP 200 with JSON beginning with the same kilo-auto/efficient model entry.
- curl https://api.kilo.ai/api/gateway/models, the current BoltAI-style endpoint without /v1, returned HTTP 200 but the body was discarded by /dev/null and not inspected.
- The command saved the new-host body to /tmp/kg_models.json and the old /v1 host body to /tmp/kg2.txt, exited 0, and used unauthenticated curl requests.

## Concepts
- Kilo AI gateway
- API endpoint discovery
- model metadata
- HTTP status probing
- BoltAI

## Files
- `/tmp/kg_models.json`
- `/tmp/kg2.txt`

_Importance: 4 · Confidence: 1_
