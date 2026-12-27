---
type: discovery
title: No-auth /responses: kilo-auto/balanced returns 401, kilo-auto/free returns 200
description: Confirmed exact 401 error code and that free tier works unauthenticated
resource: agentmemory://observation/obs_muct417o_bf379d3204f0
tags: ["Kilo AI gateway", "authentication boundary", "paid model auth required", "free tier", "discovery"]
timestamp: 2026-09-22T15:06:11.360667+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

The test confirmed that the Kilo gateway rejects unauthenticated requests to paid models (kilo-auto/balanced) with a specific PAID_MODEL_AUTH_REQUIRED 401, while free-tier models (kilo-auto/free) respond successfully without credentials. This establishes the auth boundary behavior of the /responses endpoint.

## Facts
- POST https://api.kilo.ai/api/gateway/responses with model kilo-auto/balanced and no auth returns HTTP 401
- 401 response body: {"error":{"code":"PAID_MODEL_AUTH_REQUIRED","message":"You need to sign in to use this model."},"error_type":"paid_model_auth_required"}
- POST same endpoint with model kilo-auto/free and no auth returns HTTP 200
- Free-tier response used model nex-agi/nex-n2.5-pro:free and completed successfully with cost 0
- Paid/balanced models require authentication; free models do not

## Concepts
- Kilo AI gateway
- authentication boundary
- paid model auth required
- free tier

_Importance: 5 · Confidence: 1_
