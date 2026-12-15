---
type: CommandRun
title: List available models via local API
description: Querying the local inference server endpoints
resource: agentmemory://observation/obs_mrxhtscc_60b0505c49ec
tags: ["REST API", "Model listing", "Local inference server", "commandrun"]
timestamp: 2026-07-23T12:34:20.177796+00:00
source: agentmemory
session_id: cron_2fb1c7a86634_20260723_073143
importance: 3
confidence: 1
---
# Summary

The user queried the local API to identify which models are currently hosted on the server. This confirms the server is running and provides the specific model IDs needed for subsequent LLM calls.

## Facts
- Endpoint http://127.0.0.1:8001/v1/models is active
- Available model IDs are 'system' and 'pcc'
- Models are identified as owned by 'Apple'

## Concepts
- REST API
- Model listing
- Local inference server

_Importance: 3 · Confidence: 1_
