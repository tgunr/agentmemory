---
type: CommandRun
title: Check loaded Ollama models
description: Querying local Ollama API for running models and VRAM usage
resource: agentmemory://observation/obs_mrxfn6jx_8d9e193806f2
tags: ["Ollama", "VRAM usage", "LLM inference", "commandrun"]
timestamp: 2026-07-23T11:33:12.810916+00:00
source: agentmemory
session_id: 20260723_062742_cf43a2
importance: 3
confidence: 1
---
# Summary

The system queried the local Ollama instance to verify which LLM models are currently active in memory. This confirms that llama3.2:3b is loaded and provides its VRAM footprint.

## Facts
- Ollama API is accessible at http://127.0.0.1:11434/api/ps
- Model llama3.2:3b is currently loaded
- llama3.2:3b is consuming approximately 10.05 GB of VRAM

## Concepts
- Ollama
- VRAM usage
- LLM inference

_Importance: 3 · Confidence: 1_
