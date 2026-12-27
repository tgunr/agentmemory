---
type: file_write
title: Python script to summarize Kilo gateway stream for kilo-auto/efficient
description: Tests plain and tool-calling responses via streaming API
resource: agentmemory://observation/obs_mxw0tdvl_947f7edb4a1c
tags: ["SSE streaming", "Kilo gateway", "tool calling", "httpx", "file_write"]
timestamp: 2026-12-20T15:48:35.841452+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A Python diagnostic script was written to probe the kilo-auto/efficient model through the Kilo gateway, comparing plain streaming responses against tool-enabled streams. It captures served model, reasoning length, content, finish reason, and usage for each case.

## Facts
- Script uses httpx to call Kilo gateway at BASE (default https://api.kilo.ai/api/gateway)
- Auth via Bearer token from KILO_API_KEY env var
- show_models() prints keys, supported_parameters, architecture, top_provider for kilo-auto/efficient
- stream() parses SSE chat/completions, accumulates content, reasoning, tool_calls, usage, finish_reason
- Two test streams: plain "Reply with ready" and a tool-calling scenario with a click command

## Concepts
- SSE streaming
- Kilo gateway
- tool calling
- httpx

## Files
- `unknown`

_Importance: 4 · Confidence: 1_
