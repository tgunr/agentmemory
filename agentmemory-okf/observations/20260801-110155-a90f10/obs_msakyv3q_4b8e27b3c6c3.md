---
type: discovery
title: Inspect llama serve process and router status
description: Checking running llama-server instance and API properties
resource: agentmemory://observation/obs_msakyv3q_4b8e27b3c6c3
tags: ["llama.cpp router mode", "on-demand model loading", "server inspection", "discovery"]
timestamp: 2026-08-01T16:23:16.186908+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

The user inspected the active llama-server process to verify its configuration and operational mode. The server is confirmed to be running in router mode with no models currently loaded in the cache, awaiting on-demand requests.

## Facts
- llama-server is running on PID 16904 via /opt/homebrew/bin/llama
- Server is configured in router mode with models loaded on-demand
- Listening on http://127.0.0.1:8080
- The /props endpoint confirms role: "router" and max_instances: 1
- Model presets are loaded from /Users/davec/Library/Application Support/Llama/models.ini

## Concepts
- llama.cpp router mode
- on-demand model loading
- server inspection

## Files
- `/tmp/llama-server.log`
- `/Users/davec/Library/Application Support/Llama/models.ini`

_Importance: 4 · Confidence: 1_
