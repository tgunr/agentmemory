---
type: CommandRun
title: Extracted Kilo AI Gateway API reference from HTML
description: Ran python3 /tmp/strip.py on /tmp/api-ref.html
resource: agentmemory://observation/obs_mtlp1a88_ae70027fd6e7
tags: ["API reference extraction", "OpenAI-compatible API", "SSE streaming", "chat completions", "commandrun"]
timestamp: 2026-09-03T15:42:17.859941+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 5
confidence: 1
---
# Summary

A terminal command piped an HTML file through a Python strip script to extract plain-text API reference documentation. The output reveals the Kilo AI Gateway provides an OpenAI-compatible chat completions API with non-streaming and SSE streaming response formats, including type definitions and a curl example. This captures the gateway's integration contract for model invocation.

## Facts
- Command executed: python3 /tmp/strip.py < /tmp/api-ref.html
- Source: Kilo AI Gateway API Reference documentation
- Base URL: https://api.kilo.ai/api/gateway
- Primary endpoint: POST /chat/completions (OpenAI-compatible)
- Supports streaming via SSE with stream: true parameter
- Request body includes model, messages, stream, max_tokens, temperature, top_p, stop, tools, response_format, user, seed
- Response includes id, object, created, model, choices, and usage fields
- Example curl request uses Authorization: Bearer *** header (token redacted)

## Concepts
- API reference extraction
- OpenAI-compatible API
- SSE streaming
- chat completions

## Files
- `/tmp/strip.py`
- `/tmp/api-ref.html`

_Importance: 5 · Confidence: 1_
