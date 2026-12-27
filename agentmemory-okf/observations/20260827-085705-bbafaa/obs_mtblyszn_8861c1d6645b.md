---
type: CommandRun
title: Verified localhost:8000 server listening and generation working
description: Polled port 8000 then POSTed a chat completion to confirm real output
resource: agentmemory://observation/obs_mtblyszn_8861c1d6645b
tags: ["local LLM server", "chat completion verification", "OpenAI-compatible API", "commandrun"]
timestamp: 2026-08-27T14:18:41.588372+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A polling loop confirmed the local OpenAI-compatible server was listening after 1 second, then a real chat completion request verified end-to-end generation rather than just model listing. The model produced reasoning content and stopped due to the 30-token cap, confirming functional generation.

## Facts
- Server on localhost:8000 responded to /v1/models within 1 second
- Chat completion against model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 returned id chatcmpl-2db8f2ad-068c-442b-b8cf-235cb0c2fd63
- Response included reasoning text starting with "Okay, the user asked me to say \"hi" and finish_reason "length" (max_tokens 30 reached)
- Command exited with code 0

## Concepts
- local LLM server
- chat completion verification
- OpenAI-compatible API

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
