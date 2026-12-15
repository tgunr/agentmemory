---
type: CommandRun
title: Check running Ollama processes
description: Executing pgrep to inspect local LLM services
resource: agentmemory://observation/obs_mx4xmbsy_d6d97e6b2603
tags: ["Ollama", "LLM serving", "process management", "llama-server", "commandrun"]
timestamp: 2026-12-01T16:49:20.962871+00:00
source: agentmemory
session_id: local-ca515ec0e18bcef068b5bf658d14f30cf2892b8282426d432721f169694bb2b4
importance: 2
confidence: 1
---
# Summary

The user ran pgrep to identify active Ollama processes. This confirmed that an uncensored Gemma 4 model is currently running and a llama-server is active on a specific local port.

## Facts
- Process 4660 is running /usr/local/bin/ollama serve
- Process 99667 is running ollama run satgeze/gemma4-12b-uncensored-1.5m:latest
- A llama-server is running on port 59343 via Ollama.app
- Model is loaded from /Volumes/AI/ollama/.ollama/models/

## Concepts
- Ollama
- LLM serving
- process management
- llama-server

## Files
- `/usr/local/bin/ollama`
- `/Volumes/AI/ollama/.ollama/models/blobs/sha256-c17d4cc43cbb8e5a46659036c59fcfbf2474e6b6302bdeb1809c1bf2cc41b21e`

_Importance: 2 · Confidence: 1_
