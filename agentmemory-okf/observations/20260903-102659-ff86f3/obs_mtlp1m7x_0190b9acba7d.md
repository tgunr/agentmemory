---
type: CommandRun
title: Extracted Kilo AI gateway API reference from HTML
description: Ran strip.py on /tmp/api-ref.html and tailed last 5000 chars
resource: agentmemory://observation/obs_mtlp1m7x_0190b9acba7d
tags: ["AI gateway API", "chat completions", "SSE streaming", "function/tool calling", "API documentation extraction", "commandrun"]
timestamp: 2026-09-03T15:42:33.401890+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 4
confidence: 1
---
# Summary

A terminal command piped /tmp/api-ref.html through a Python strip script and displayed the final 5000 characters, revealing the Kilo AI gateway OpenAI-compatible chat completions API specification including request/response types, streaming via SSE, and function calling with repair capabilities.

## Facts
- API base: https://api.kilo.ai/api/gateway/chat/completions
- ChatCompletionRequest fields: model, messages, stream (default false), max_tokens, temperature (0-2), top_p (0-1), stop, frequency_penalty (-2 to 2), presence_penalty (-2 to 2), tools, tool_choice, response_format, user, seed
- Message roles: system, user, assistant (content string|null, optional tool_calls), tool (requires tool_call_id)
- ContentPart types: text, image_url (with optional detail)
- Tool type: function with JSON Schema parameters; ToolChoice: none | auto | required | {type: function, function: {name}}
- Non-streaming response includes id, object, created, model, choices (index, message, finish_reason: stop|length|tool_calls|content_filter), usage (prompt_tokens, completion_tokens, total_tokens)
- Streaming response uses SSE ChatCompletionChunk with delta and optional usage only in final chunk
- Gateway supports automatic tool call repair (duplicate calls, orphan cleanup); example uses model anthropic/claude-sonnet-4.5

## Concepts
- AI gateway API
- chat completions
- SSE streaming
- function/tool calling
- API documentation extraction

## Files
- `/tmp/api-ref.html`
- `/tmp/strip.py`

_Importance: 4 · Confidence: 1_
