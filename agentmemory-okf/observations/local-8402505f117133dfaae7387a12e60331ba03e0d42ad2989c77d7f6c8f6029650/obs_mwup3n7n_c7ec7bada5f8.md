---
type: CommandRun
title: Configure agentmemory to use local Ollama model
description: Modified ~/.agentmemory/.env to point to localhost Ollama instead of Kilo AI gateway
resource: agentmemory://observation/obs_mwup3n7n_c7ec7bada5f8
tags: ["Ollama local LLM server", "environment variable configuration", ".env file editing", "OpenAI-compatible API endpoint", "commandrun"]
timestamp: 2026-11-24T12:53:10.595718+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 6
confidence: 1
---
# Summary

A command edited the agentmemory environment configuration to route the model through a local Ollama server on port 11434 using qwen3:14b, disabling the Kilo AI gateway entries. This changes the default LLM backend for agentmemory from a cloud gateway to a local model.

## Facts
- Commented out OPENAI_BASE_URL=https://api.kilo.ai/api/gateway and OPENAI_MODEL=kilo/kilo-auto/balanced in ~/.agentmemory/.env
- Set OPENAI_BASE_URL=http://127.0.0.1:11434/v1 and OPENAI_MODEL=qwen3:14b
- Used sed with macOS-style empty backup extension (sed -i '') and grep verification output confirmed the new env values with exit_code 0

## Concepts
- Ollama local LLM server
- environment variable configuration
- .env file editing
- OpenAI-compatible API endpoint

## Files
- `~/.agentmemory/.env`

_Importance: 6 · Confidence: 1_
