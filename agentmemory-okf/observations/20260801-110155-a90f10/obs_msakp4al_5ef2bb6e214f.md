---
type: file_edit
title: Updated llamacpp API endpoint port in Hermes config
description: Changed llamacpp api URL from port 8080 to 8081
resource: agentmemory://observation/obs_msakp4al_5ef2bb6e214f
tags: ["Hermes config", "llamacpp endpoint", "local LLM provider", "file_edit"]
timestamp: 2026-08-01T16:15:41.561256+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

Updated the Hermes configuration to point the llamacpp provider at port 8081 instead of 8080. This aligns the local LLM endpoint with the currently running llamacpp server instance.

## Facts
- File modified: /Users/davec/.hermes/config.yaml
- llamacpp api changed from http://127.0.0.1:8080/v1 to http://127.0.0.1:8081/v1
- api_key remains "not-needed"; default_model remains llama3.2:3b; discover_models remains false

## Concepts
- Hermes config
- llamacpp endpoint
- local LLM provider

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
