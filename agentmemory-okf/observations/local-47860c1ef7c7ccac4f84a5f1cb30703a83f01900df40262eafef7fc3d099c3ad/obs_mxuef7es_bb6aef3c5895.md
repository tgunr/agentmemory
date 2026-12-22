---
type: FileRead
title: Read hermes-agent API Server documentation
description: Terminal command displayed the first 160 lines of the API Server guide.
resource: agentmemory://observation/obs_mxuef7es_bb6aef3c5895
tags: ["OpenAI-compatible API", "hermes-agent API server", "hermes gateway", "X-Hermes-Session-Key", "durable admission queue", "streaming tool progress", "iteration budget exhaustion", "finish_reason and terminal status semantics", "fileread"]
timestamp: 2026-12-19T12:33:56.548722+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 2
confidence: 1
---
# Summary

The agent read the API Server guide to understand how to expose hermes-agent as an OpenAI-compatible backend and how conversation and cancellation semantics work. This matters for integrating frontends and for correctly interpreting run and response terminal states.

## Facts
- The document describes exposing hermes-agent as an OpenAI-compatible HTTP endpoint for frontends such as Open WebUI, LobeChat, LibreChat, NextChat, and ChatBox.
- The agent handles requests with its full toolset including terminal, file operations, web search, memory, and skills, and can stream inline tool progress indicators.
- The docs recommend running hermes setup --portal once before starting the API server so frontends get a tool-equipped backend; a Nous Portal subscription can cover 300+ models plus web/image/TTS/browser via Tool Gateway.
- Enabling the API server requires API_SERVER_ENABLED=true and an API server key in ~/.hermes/.env; optional API_SERVER_CORS_ORIGINS is needed only if a browser must call Hermes directly.
- Starting the gateway with hermes gateway listens on http://127.0.0.1:8642, and clients point to http://localhost:8642/v1 for OpenAI-compatible requests.
- Requests use a durable admission queue; /v1/runs and /v1/responses retain conversation identity declared by X-Hermes-Session-Key, with explicit session or response chains taking precedence.
- A nonempty /v1/runs conversation_history is authoritative even with an explicit session_id; otherwise session continuation loads history when the turn executes after earlier queued work finishes.
- Runs polling and SSE agree on cancelled or failed terminal statuses, and Chat Completions reports finish_reason cancelled for interrupted turns and error for failures rather than a successful stop.
- Exhausting agent.max_turns still returns a wrap-up answer; Chat Completions uses finish_reason length with hermes.error_code iteration_budget_exhausted, while Responses reports status incomplete.
- Structured image content remains structured through execution and is not interpreted as a gateway slash command.

## Concepts
- OpenAI-compatible API
- hermes-agent API server
- hermes gateway
- X-Hermes-Session-Key
- durable admission queue
- streaming tool progress
- iteration budget exhaustion
- finish_reason and terminal status semantics

## Files
- `/home/davec/.hermes/hermes-agent/apps/docs/content/en/user-guide/features/api-server.md`

_Importance: 2 · Confidence: 1_
