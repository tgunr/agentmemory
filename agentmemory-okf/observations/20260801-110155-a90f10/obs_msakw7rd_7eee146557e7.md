---
type: CommandRun
title: Inspect Llama/Ollama launchd jobs and model load endpoints
description: Checked local services and attempted Ollama model-load API variants
resource: agentmemory://observation/obs_msakw7rd_7eee146557e7
tags: ["launchd", "Ollama", "Llama.app", "local model server", "HTTP 404", "commandrun"]
timestamp: 2026-08-01T16:21:12.565806+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The command identified active local Llama and Ollama services, including launchd jobs and running processes. Attempts to load a model through common Ollama HTTP endpoints on port 8080 both returned 404, while the active Ollama server appears to be listening on port 61274.

## Facts
- launchctl shows com.davec.ollama-lan at PID 47196, com.ollama.ollama, net.polymicro.ollama, and Llama.app at PID 14667
- POST http://127.0.0.1:8080/v1/models/load returns HTTP 404
- POST http://127.0.0.1:8080/models/load returns HTTP 404
- Llama.app runs as PID 14667 with parent PID 1
- Ollama llama-server runs as PID 16036 under parent PID 47196 on 127.0.0.1:61274
- Ollama server is offline with no web UI and serves a model from /Volumes/AI/ollama/.ollama/models/blobs

## Concepts
- launchd
- Ollama
- Llama.app
- local model server
- HTTP 404

_Importance: 5 · Confidence: 1_
