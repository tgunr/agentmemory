---
type: CommandRun
title: Benchmarking Ollama LLMs for fact extraction
description: Ran Python script via terminal testing 9 local models against Ollama API
resource: agentmemory://observation/obs_mrtpgdiw_c77bf5d2538b
tags: ["Ollama local LLM API", "LLM model benchmarking", "fact extraction from text", "commandrun"]
timestamp: 2026-07-20T20:56:46.705127+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A Python script benchmarked 9 local Ollama models by sending them a fact extraction prompt via curl. Most models completed successfully with response times ranging from 1.9s to 16.5s and output lengths from 275 to 728 characters. qwen3:1.7b returned zero characters despite completing in 10.1s, and smollm3 failed with a slicing exception. This helps identify which small models are viable for the agent memory fact extraction task.

## Facts
- Command executed in /Volumes/AI/agentmemory using Ollama local API at http://127.0.0.1:11434/v1/chat/completions
- Tested 9 models: llama3.2:3b, qwen3:1.7b, qwen3:0.6b, phi3:mini, mistral:latest, qwen2.5-coder:1.5b, qwen3:1.7b-64k, gemma3:270m, smollm3
- Results: llama3.2:3b 7.8s/659chars, qwen3:1.7b 10.1s/0chars, qwen3:0.6b 4.8s/275chars, phi3:mini 16.5s/728chars, mistral:latest 13.8s/548chars, qwen2.5-coder:1.5b 3.9s/654chars, qwen3:1.7b-64k 9.7s/460chars, gemma3:270m 1.9s/359chars
- smollm3 raised exception "slice(None, 50, None)" and qwen3:1.7b returned empty output
- Script extracted 3 key facts from prompt text with max_tokens=400, non-streaming, 120s max-time per request

## Concepts
- Ollama local LLM API
- LLM model benchmarking
- fact extraction from text

## Files
- `/Volumes/AI/agentmemory`
- `/tmp/sem_prompt.txt`

_Importance: 5 · Confidence: 1_
