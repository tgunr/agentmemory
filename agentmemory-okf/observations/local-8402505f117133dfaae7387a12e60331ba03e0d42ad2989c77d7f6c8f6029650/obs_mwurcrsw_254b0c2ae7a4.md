---
type: file_edit
title: Switch .env OpenAI endpoint to Kilo gateway
description: Updated ~/.agentmemory/.env model provider configuration
resource: agentmemory://observation/obs_mwurcrsw_254b0c2ae7a4
tags: ["environment configuration", "LLM provider switch", "OpenAI-compatible API", "file_edit"]
timestamp: 2026-11-24T13:56:15.680830+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

The .env file in ~/.agentmemory was updated to point at the Kilo API gateway instead of the local Ollama instance, and the model was switched from qwen3:1.7b to kilo-auto/efficient. This redirects the agent's LLM calls to Kilo's hosted efficient model.

## Facts
- OPENAI_BASE_URL changed from http://127.0.0.1:11434/v1 to https://api.kilo.ai/api/gateway/v1
- OPENAI_MODEL changed from qwen3:1.7b to kilo-auto/efficient
- Edited via sed in-place on ~/.agentmemory/.env
- Command exited 0 with no error

## Concepts
- environment configuration
- LLM provider switch
- OpenAI-compatible API

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
