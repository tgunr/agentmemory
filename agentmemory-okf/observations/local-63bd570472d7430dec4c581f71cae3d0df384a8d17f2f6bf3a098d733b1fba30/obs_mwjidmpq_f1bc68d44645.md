---
type: CommandRun
title: Probed Kilo AI gateway endpoints and model list
description: Terminal curl checks of /api/gateway/models, chat completions, and /api/v1/models
resource: agentmemory://observation/obs_mwjidmpq_f1bc68d44645
tags: ["Kilo AI gateway", "model listing API", "paid model authentication", "curl endpoint probing", "commandrun"]
timestamp: 2026-11-16T16:59:31.252302+00:00
source: agentmemory
session_id: local-63bd570472d7430dec4c581f71cae3d0df384a8d17f2f6bf3a098d733b1fba30
importance: 6
confidence: 1
---
# Summary

Terminal probes were run to verify how the Kilo AI gateway behaves without /v1 and whether chat completions work for the test model. The key finding is that unauthenticated chat completion with a paid model returns HTTP 401 requiring sign-in, while the model listing endpoint reports 468 available models. This matters for configuring API verification against the correct gateway endpoint.

## Facts
- GET https://api.kilo.ai/api/gateway/models (no /v1) returns a JSON data array whose first entry is kilo-auto/efficient.
- POST https://api.kilo.ai/api/gateway/chat/completions with model anthropic/claude-sonnet-4.6 returns HTTP 401 with error code PAID_MODEL_AUTH_REQUIRED and message "You need to sign in to use this model."
- GET https://ai-gateway.kilo.ai/api/v1/models returns 468 models total; sample IDs include kilo-auto/efficient, kilo-auto/free, anthropic/claude-opus-5.5, openai/gpt-6.1-sol, deepseek/deepseek-v4.1-flash-1017, z-ai/glm-5.3-flash, tencent/hy4-flash, and qwen/qwen4-max.
- The terminal command was flagged for script execution via -e/-c but auto-approved by a previously saved 'always' approval.

## Concepts
- Kilo AI gateway
- model listing API
- paid model authentication
- curl endpoint probing

_Importance: 6 · Confidence: 1_
