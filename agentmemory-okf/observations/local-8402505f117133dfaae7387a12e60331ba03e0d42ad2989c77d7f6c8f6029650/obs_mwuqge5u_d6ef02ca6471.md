---
type: CommandRun
title: Reconfigured agent memory LLM to local Ollama
description: Ran Python script in ~/.agentmemory to edit .env
resource: agentmemory://observation/obs_mwuqge5u_d6ef02ca6471
tags: [".env file editing", "LLM provider repointing", "Ollama local inference", "environment variable configuration", "commandrun"]
timestamp: 2026-11-24T13:31:05.010843+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A Python script run via terminal modified ~/.agentmemory/.env to repoint the LLM configuration from Kilo AI to a local Ollama instance at http://127.0.0.1:11434/v1, switching the model to qwen3:14b. It also removed an orphaned raw API key line and verified the final configuration printed successfully.

## Facts
- Command executed in ~/.agentmemory directory
- Removed orphaned raw key line starting with eyJhbG from .env
- Set OPENAI_BASE_URL=http://127.0.0.1:11434/v1
- Set OPENAI_MODEL=qwen3:14b
- OPENAI_API_KEY and AGENTMEMORY_LLM_PROVIDER=openai retained in config
- Script exited with code 0 and verified changes successfully

## Concepts
- .env file editing
- LLM provider repointing
- Ollama local inference
- environment variable configuration

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
