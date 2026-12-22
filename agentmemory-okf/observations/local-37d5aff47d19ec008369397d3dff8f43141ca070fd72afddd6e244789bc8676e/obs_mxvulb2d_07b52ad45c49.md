---
type: FileRead
title: Read Hermes API Server documentation
description: Displayed first 120 lines of api-server.md from hermes-agent docs
resource: agentmemory://observation/obs_mxvulb2d_07b52ad45c49
tags: ["OpenAI-compatible API server", "Hermes gateway", "API Server", "fileread"]
timestamp: 2026-12-20T12:54:21.251386+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 3
confidence: 1
---
# Summary

Read the first 120 lines of the API Server user guide for hermes-agent. The document explains how to enable and run an OpenAI-compatible API gateway that fronts the hermes-agent toolset, allowing frontends like Open WebUI and LobeChat to connect as backends.

## Facts
- API server exposes hermes-agent as OpenAI-compatible HTTP endpoint on port 8642 at /v1
- Enabled via API_SERVER_ENABLED=true and API_SERVER_KEY in ~/.hermes/.env
- Started with `hermes gateway` command
- Supports chat completions, responses, runs endpoints with session keys and idempotency keys
- Documentation covers conversation semantics, iteration budget exhaustion, and idempotency keys

## Concepts
- OpenAI-compatible API server
- Hermes gateway
- API Server

## Files
- `apps/docs/content/en/user-guide/features/api-server.md`

_Importance: 3 · Confidence: 1_
