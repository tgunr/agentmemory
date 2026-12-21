---
type: CommandRun
title: Unloaded and deleted local Ollama model
description: Cleanup of a quantized DeepSeek-R1 model via Ollama API and ollama rm
resource: agentmemory://observation/obs_mwzg84i3_cc9294e9d46c
tags: ["Ollama", "model unloading", "ollama rm", "keep_alive", "local LLM deployment", "commandrun"]
timestamp: 2026-11-27T20:43:33.963537+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 5
confidence: 1
---
# Summary

The agent cleaned up a local Ollama model by first unloading it through the HTTP API, then deleting it with ollama rm. The operation completed successfully and removed the model from the local Ollama setup.

## Facts
- Sent an Ollama API request to http://localhost:11434/api/generate with model DeepSeek-R1-Distill-Qwen-14B-Uncensored.i1-IQ1_M-1738611042937:latest and keep_alive set to 0 to unload it.
- The API response had done true and done_reason "unload" with an empty response field.
- Ran ollama rm for the same model tag and received "deleted 'DeepSeek-R1-Distill-Qwen-14B-Uncensored.i1-IQ1_M-1738611042937:latest'".
- The terminal command exited with code 0 and status ok.

## Concepts
- Ollama
- model unloading
- ollama rm
- keep_alive
- local LLM deployment

_Importance: 5 · Confidence: 1_
