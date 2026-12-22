---
type: CommandRun
title: Service health check confirms Ollama up, port 8000 down
description: Terminal curl checks on ports 8000 and 11434
resource: agentmemory://observation/obs_mtbmvdh9_45d2f09f5ba8
tags: ["service health check", "curl port connectivity", "Ollama API", "commandrun"]
timestamp: 2026-08-27T14:44:01.147637+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 3
confidence: 1
---
# Summary

A terminal command verified the expected infrastructure state: the service on port 8000 is down while Ollama on port 11434 is reachable. This confirms the correct services are running for the local deployment.

## Facts
- HTTP service on 127.0.0.1:8000/v1/models is down
- Ollama API on 127.0.0.1:11434/api/tags is up and responding
- Both curl checks used 3-second timeouts and completed with exit code 0

## Concepts
- service health check
- curl port connectivity
- Ollama API

_Importance: 3 · Confidence: 1_
