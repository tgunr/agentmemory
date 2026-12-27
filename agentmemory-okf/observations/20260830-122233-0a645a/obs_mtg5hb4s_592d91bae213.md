---
type: CommandRun
title: Killed llama_cpp process due to context window overflow
description: Process proc_f68874172ad3 terminated via process.kill
resource: agentmemory://observation/obs_mtg5hb4s_592d91bae213
tags: ["llama_cpp", "context window overflow", "token limit exceeded", "server process kill", "commandrun"]
timestamp: 2026-08-30T18:36:02.322492+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A running llama_cpp server process was killed. It had crashed with an unhandled TaskGroup exception because a request required 19127 tokens while the model's context window is only 8192 tokens. The process was terminated to clean up the failed server instance.

## Facts
- Process session_id: proc_f68874172ad3
- Status: killed, termination_source: process.kill
- Underlying error: ValueError: Requested tokens (19127) exceed context window of 8192
- Failure occurred in llama_cpp/server/app.py get_event_publisher while streaming chat completion chunks
- Conversion path: llama_chat_format._convert_text_completion_chunks_to_chat -> llama._create_completion

## Concepts
- llama_cpp
- context window overflow
- token limit exceeded
- server process kill

## Files
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/app.py`
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/llama_chat_format.py`
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/llama.py`

_Importance: 5 · Confidence: 1_
