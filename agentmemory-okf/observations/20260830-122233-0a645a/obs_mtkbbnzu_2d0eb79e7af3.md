---
type: CommandRun
title: Proxy health and config inspection on pve.local
description: Proxy is healthy but upstream llama returned 404; log shows a prior connection refusal
resource: agentmemory://observation/obs_mtkbbnzu_2d0eb79e7af3
tags: ["llama proxy health check", "upstream connection refused", "provider restrictions", "Mistral model configuration", "commandrun"]
timestamp: 2026-09-02T16:30:41.462694+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

The remote proxy itself is running and serving requests, but its upstream llama backend reported 404 at health-check time and the log contains a prior connection-refused error. The Hermes configuration includes channel/chat/room allow-lists and multiple Mistral model entries, while no relevant provider restriction environment variables were present.

## Facts
- Proxy health endpoint returned {"status":"ok","llama":404}
- Recent proxy log includes an httpx.ConnectError: [Errno 111] Connection refused
- Proxy log also shows successful GET /health and POST /v1/chat/completions with HTTP 200 responses
- Config at ~/.hermes/config.yaml contains allowed_channels, allowed_chats, and allowed_rooms entries
- Config references mistral, mistral-nemo, and dolphin-mistral models
- No matching allowed/provider/permit environment variables were found

## Concepts
- llama proxy health check
- upstream connection refused
- provider restrictions
- Mistral model configuration

## Files
- `/tmp/llama_proxy.log`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
