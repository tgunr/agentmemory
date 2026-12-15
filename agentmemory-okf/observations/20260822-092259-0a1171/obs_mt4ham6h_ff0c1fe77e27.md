---
type: CommandRun
title: Test Nous Research Inference API
description: Running Python script to verify access to tencent/hy3:free model
resource: agentmemory://observation/obs_mt4ham6h_ff0c1fe77e27
tags: ["Inference API", "HTTP 403 Forbidden", "Model access control", "commandrun"]
timestamp: 2026-08-22T14:33:31.335128+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 4
confidence: 1
---
# Summary

The user attempted to run a script to test the Nous Research inference API using a specific model (tencent/hy3:free). The request was rejected with a 403 Forbidden error (code 1010), indicating a permissions or authentication issue.

## Facts
- Authentication token retrieved from /Users/davec/.hermes/shared/nous_auth.json
- Inference API endpoint: https://inference-api.nousresearch.com/v1/chat/completions
- Request failed with HTTP 403 error
- Error code 1010 received from server

## Concepts
- Inference API
- HTTP 403 Forbidden
- Model access control

## Files
- `/Users/davec/.hermes/shared/nous_auth.json`

_Importance: 4 · Confidence: 1_
