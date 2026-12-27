---
type: discovery
title: Stray llama server on port 8080 uses models.ini; tested model IDs return 400
description: Investigated PID 13957 to identify correct model id for chat completions
resource: agentmemory://observation/obs_msakn8du_b6b65a015a8e
tags: ["llama.cpp server", "models.ini preset", "OpenAI-compatible chat completions", "model id resolution", "discovery"]
timestamp: 2026-08-01T16:14:13.502438+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

A stray llama.cpp server (PID 13957) is listening on port 8080 and loaded from a models.ini preset. Several guessed model identifiers all failed with HTTP 400, so the actual model id must be read from the preset file before chat completions can succeed.

## Facts
- PID 13957 (PPID 13916) runs /opt/homebrew/bin/llama serve with --models-preset "/Users/davec/Library/Application Support/Llama/models.ini", --port 8080, --models-max 1, --fit-target 2048, --sleep-idle-seconds 300, --jinja, --spec-default
- Chat completion requests to http://127.0.0.1:8080/v1/chat/completions with model ids "LLaMA_CPP", "server", "llama3.2-3b.gguf", and "local-model" all returned HTTP 400
- Correct model id likely defined in models.ini; not yet determined

## Concepts
- llama.cpp server
- models.ini preset
- OpenAI-compatible chat completions
- model id resolution

## Files
- `/Users/davec/Library/Application Support/Llama/models.ini`

_Importance: 4 · Confidence: 1_
