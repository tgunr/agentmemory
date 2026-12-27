---
type: CommandRun
title: Checked agentmemory environment configuration
description: Inspected selected variables in ~/.agentmemory/.env
resource: agentmemory://observation/obs_mwuprxi1_5a865b7d31e6
tags: ["agentmemory configuration", "Ollama", "LLM endpoint", "commandrun"]
timestamp: 2026-11-24T13:12:03.673471+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 2
confidence: 1
---
# Summary

The terminal command inspected agentmemory LLM-related environment variables. It confirmed a local Ollama-compatible endpoint, model qwen3:14b, disabled auto compression, and a configured API key.

## Facts
- Command succeeded with exit code 0
- OPENAI_BASE_URL=http://127.0.0.1:11434/v1
- OPENAI_MODEL=qwen3:14b
- AGENTMEMORY_AUTO_COMPRESS=false
- OPENAI_API_KEY is set; value omitted for security

## Concepts
- agentmemory configuration
- Ollama
- LLM endpoint

## Files
- `~/.agentmemory/.env`

_Importance: 2 · Confidence: 1_
