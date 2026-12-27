---
type: Search
title: Located FastAPI app and chat endpoint in llama_cpp server
description: SSH to pve.local; grepped llama_cpp/server/app.py for app definition and create_chat_completion
resource: agentmemory://observation/obs_mtg5tuo8_65ef57cec7a0
tags: ["FastAPI application", "llama-cpp-python server", "create_chat_completion endpoint", "search"]
timestamp: 2026-08-30T18:45:47.525419+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

Searched the llama-cpp-python server app on pve.local to locate the FastAPI application instance and the chat completions endpoint. The app is constructed at line 134 with middleware added at line 140, and the async create_chat_completion handler lives at line 408, confirming where the /v1/chat/completions route logic resides.

## Facts
- Target host: pve.local
- File: ~/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/app.py
- Line 134: app = FastAPI(
- Line 140: app.add_middleware(
- Line 408: async def create_chat_completion(
- Command exited with code 0; no errors

## Concepts
- FastAPI application
- llama-cpp-python server
- create_chat_completion endpoint

## Files
- `~/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/app.py`

_Importance: 4 · Confidence: 1_
