---
type: CommandRun
title: Unload Ollama models to free RAM
description: POST keep_alive:0 to Ollama API for qwen3 models, then check for resident llama-server processes
resource: agentmemory://observation/obs_mtblxsmf_077613437eee
tags: ["Ollama model unloading", "keep_alive API parameter", "llama-server process", "RAM memory management", "commandrun"]
timestamp: 2026-08-27T14:17:54.467824+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to unload loaded Ollama models (qwen3:14b-128k and qwen3:latest-128k) by calling the Ollama generate API with keep_alive set to 0, then verified no llama-server processes remained resident. This was done to free system RAM. The operation succeeded with no resident processes detected.

## Facts
- Sent POST requests to http://localhost:11434/api/generate with keep_alive:0 for models qwen3:14b-128k and qwen3:latest-128k
- Command completed with exit code 0
- Output confirmed "freed" and reported "no llama-server resident"
- No llama-server processes were found running after model unload attempt

## Concepts
- Ollama model unloading
- keep_alive API parameter
- llama-server process
- RAM memory management

_Importance: 3 · Confidence: 1_
