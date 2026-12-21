---
type: FileRead
title: Read API Server user guide documentation
description: Hermes Agent API Server feature docs at apps/docs/content/en/user-guide/features/api-server.md
resource: agentmemory://observation/obs_mxuagvza_34c83e981948
tags: ["API Server documentation", "OpenAI-compatible API", "Hermes Agent", "API server configuration", "Conversation semantics", "fileread"]
timestamp: 2026-12-19T10:43:16.582434+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

Read the API Server user guide documentation, which describes how Hermes Agent exposes an OpenAI-compatible API backend for frontends like Open WebUI, LobeChat, and LibreChat. The doc covers quick start setup via environment variables and the `hermes gateway` command, plus conversation and terminal-result semantics across the chat completions, runs, and responses endpoints.

## Facts
- File read at /home/davec/.hermes/hermes-agent/apps/docs/content/en/user-guide/features/api-server.md
- API server exposes Hermes as an OpenAI-compatible HTTP endpoint on http://127.0.0.1:8642/v1
- Requires API_SERVER_ENABLED=true and API_SERVER_KEY in ~/.hermes/.env; started with `hermes gateway`
- Supports /v1/chat/completions, /v1/runs, and /v1/responses endpoints
- Session continuation uses X-Hermes-Session-Key header
- Iteration budget exhaustion returns finish_reason "length" with error_code "iteration_budget_exhausted"
- Docs reference Nous Portal subscription and Tool Gateway for 300+ models plus web/image/TTS/browser

## Concepts
- API Server documentation
- OpenAI-compatible API
- Hermes Agent
- API server configuration
- Conversation semantics

## Files
- `/home/davec/.hermes/hermes-agent/apps/docs/content/en/user-guide/features/api-server.md`

_Importance: 3 · Confidence: 1_
