---
type: CommandRun
title: Checked Ollama models and system resources
description: Local environment diagnostic command
resource: agentmemory://observation/obs_mxuco2lx_31d92924642c
tags: ["Ollama", "embedding models", "system resources", "commandrun"]
timestamp: 2026-12-19T11:44:50.997699+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

The command queried the local Ollama API for available models and inspected memory and CPU count. It found three embedding models available and substantial free memory and 56 processors.

## Facts
- Ollama at localhost:11434 returned 3 models: qwen3-embedding:latest, nomic-embed-text:latest, mxbai-embed-large:latest
- System memory: 204 GB total, 85 GB used, 85 GB free, 118 GB available
- System has 56 logical processors (nproc)

## Concepts
- Ollama
- embedding models
- system resources

_Importance: 2 · Confidence: 1_
