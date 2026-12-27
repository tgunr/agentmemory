---
type: CommandRun
title: Check agentmemory logs for LLM errors and runtime env vars
description: Inspected latest agentmemory log and process environment
resource: agentmemory://observation/obs_mxudbukg_68757c082c00
tags: ["ECONNREFUSED", "Ollama", "LLM provider configuration", "commandrun"]
timestamp: 2026-12-19T12:03:20.320746+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

The latest agentmemory log shows 9 ECONNREFUSED errors, indicating the LLM backend at localhost:11434 (Ollama) was unreachable during those calls. The running agentmemory process is configured to use the OpenAI-compatible provider pointing at Ollama with qwen3:8b, 512 max tokens, and a 150s timeout.

## Facts
- 9 ECONNREFUSED errors found in the latest agentmemory log
- No timed out, OpenAI API error, or fetch failed entries in recent log tail
- AGENTMEMORY_LLM_PROVIDER=openai
- OPENAI_BASE_URL=http://localhost:11434/v1 (Ollama endpoint)
- OPENAI_MODEL=qwen3:8b
- MAX_TOKENS=512
- OPENAI_TIMEOUT_MS=150000

## Concepts
- ECONNREFUSED
- Ollama
- LLM provider configuration

## Files
- `/home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log`

_Importance: 5 · Confidence: 1_
