---
type: CommandRun
title: Diagnosed localhost:8001 chat completions with and without tools
description: Terminal curl check of OpenAI-compatible /v1/chat/completions streaming behavior
resource: agentmemory://observation/obs_mujtmp5r_cd1b26bd8e29
tags: ["OpenAI-compatible chat completions", "tool calling", "SSE streaming", "curl", "Kilo models list", "apple-fm", "commandrun"]
timestamp: 2026-09-27T12:55:05.435636+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

A terminal diagnostic compared the localhost:8001 chat completion endpoint with and without a tool definition. Both requests returned streamed assistant-role chunks, indicating the tools parameter did not prevent streaming or break the initial response. The attempted apple-fm model lookup returned nothing.

## Facts
- Sent two POST requests to http://localhost:8001/v1/chat/completions with model "system", max_tokens 100, and a user message "hi".
- One request included a tools array with a function named f (description "d", parameters object with empty properties); the other omitted tools.
- Both responses were SSE-streamed chat.completion chunks beginning with data: JSON and returned assistant role deltas; the with-tools response id was chatcmpl-17AE07BA-B4B4-44FB-9252-72D6621985E4 and the without-tools id was chatcmpl-5BE35A6E-78A0-4CD7-AF63-6404EBACA7A9.
- Each response was truncated by head -c 150, so only the initial chunk was visible.
- The kilo models list command filtered for apple-fm produced no output; the terminal command exited 0 with no error.

## Concepts
- OpenAI-compatible chat completions
- tool calling
- SSE streaming
- curl
- Kilo models list
- apple-fm

_Importance: 4 · Confidence: 1_
