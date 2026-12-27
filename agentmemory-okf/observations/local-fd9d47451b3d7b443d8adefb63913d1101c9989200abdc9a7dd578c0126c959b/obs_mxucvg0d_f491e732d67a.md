---
type: file_edit
title: Configured agentmemory to use local Ollama LLM
description: Updated ~/.agentmemory/.env to point at localhost:11434 with qwen3:8b
resource: agentmemory://observation/obs_mxucvg0d_f491e732d67a
tags: ["Ollama local LLM", "agentmemory configuration", "OpenAI-compatible endpoint", "file_edit"]
timestamp: 2026-12-19T11:50:34.957982+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

Modified the agentmemory configuration to route LLM calls through a local Ollama instance (qwen3:8b) via the OpenAI-compatible endpoint, and recorded a backup of the prior .env. This switches agentmemory off any remote provider onto the local model.

## Facts
- Backed up original .env to .env.bak-<timestamp>
- Set OPENAI_BASE_URL=http://localhost:11434/v1
- Set OPENAI_MODEL=qwen3:8b
- Set OPENAI_API_KEY=ollama-local
- Added AGENTMEMORY_LLM_PROVIDER=openai

## Concepts
- Ollama local LLM
- agentmemory configuration
- OpenAI-compatible endpoint

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
