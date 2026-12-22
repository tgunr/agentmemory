---
type: CommandRun
title: NousResearch inference API returns 403 Forbidden
description: Terminal probe of model listing endpoints
resource: agentmemory://observation/obs_mtk4p5h2_ff09bb7acfac
tags: ["API endpoint probing", "HTTP 403 Forbidden", "NousResearch inference API", "model discovery", "commandrun"]
timestamp: 2026-09-02T13:25:13.327980+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 3
confidence: 1
---
# Summary

A Python diagnostic script probed two NousResearch inference API endpoints to list available models. Both requests were rejected with HTTP 403 Forbidden, indicating the endpoints require authentication or are blocking the client. The shell command itself completed successfully, but no model metadata was obtained.

## Facts
- https://inference-api.nousresearch.com/v1/models returned HTTP 403 Forbidden
- https://inference-api.nousresearch.com/models returned HTTP 403 Forbidden
- Python urllib.request script with 15s timeout attempted both endpoints
- Shell command exited with code 0 despite API errors
- No model data was retrieved due to authentication/authorization block

## Concepts
- API endpoint probing
- HTTP 403 Forbidden
- NousResearch inference API
- model discovery

_Importance: 3 · Confidence: 1_
