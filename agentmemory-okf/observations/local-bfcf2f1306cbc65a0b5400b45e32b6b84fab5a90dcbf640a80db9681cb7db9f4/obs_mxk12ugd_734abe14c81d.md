---
type: CommandRun
title: Ollama API Connectivity Test
description: Testing local Ollama endpoints via curl
resource: agentmemory://observation/obs_mxk12ugd_734abe14c81d
tags: ["Ollama API", "REST API troubleshooting", "GGUF", "network timeout", "commandrun"]
timestamp: 2026-12-12T06:22:43.117329+00:00
source: agentmemory
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
importance: 5
confidence: 1
---
# Summary

Ran a loop of curl commands to check the availability of various Ollama API endpoints. While api/ps is responsive, the tags and models endpoints timed out, suggesting potential routing or service configuration issues despite the model being visible in the process list.

## Facts
- Endpoint http://192.168.88.7:11434/api/tags timed out (000 status)
- Endpoint http://192.168.88.7:11434/v1/models timed out (000 status)
- Endpoint http://192.168.88.7:11434/api/ps returned 200 OK
- Available model: satgeze/gemma4-12b-uncensored-1.5m:latest (GGUF format)

## Concepts
- Ollama API
- REST API troubleshooting
- GGUF
- network timeout

_Importance: 5 · Confidence: 1_
