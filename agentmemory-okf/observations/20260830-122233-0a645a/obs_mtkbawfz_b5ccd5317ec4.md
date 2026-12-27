---
type: CommandRun
title: Agent LLM streaming failures against local model server
description: SSH tail of ~/.hermes/logs/errors.log and agent.log on pve.local
resource: agentmemory://observation/obs_mtkbawfz_b5ccd5317ec4
tags: ["LLM backend 500 error", "streaming chat completion", "local model server", "retry backoff", "commandrun"]
timestamp: 2026-09-02T16:30:05.753110+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The local OpenAI-compatible backend at 127.0.0.1:9091 returned HTTP 500 while the Hermes agent attempted a streaming chat completion for qwen2.5-7b-instruct. The agent retried with backoff but streaming still failed before delivery; the captured log tail is truncated so the final outcome is not visible.

## Facts
- Provider: custom, base_url=http://127.0.0.1:9091/v1, model=/home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- openai.InternalServerError (HTTP 500) raised in relay_llm.py __init__ during stream_factory; streaming failed before delivery
- conversation_loop retried API call (attempt 2/3) with ~6s backoff; logged in thread Thread-7 run_agent
- Stack originates in chat_completion_helpers._open_stream -> request_client.chat.completions.create (openai SDK)
- Log timestamp around 2026-09-02 11:25:26 UTC; session id 20260902_111034_e88845

## Concepts
- LLM backend 500 error
- streaming chat completion
- local model server
- retry backoff

## Files
- `/home/davec/.hermes/logs/errors.log`
- `/home/davec/.hermes/logs/agent.log`
- `/home/davec/.hermes/hermes-agent/agent/relay_llm.py`
- `/home/davec/.hermes/hermes-agent/agent/chat_completion_helpers.py`

_Importance: 5 · Confidence: 1_
