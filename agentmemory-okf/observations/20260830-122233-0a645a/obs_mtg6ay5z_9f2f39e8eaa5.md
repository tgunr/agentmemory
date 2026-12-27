---
type: CommandRun
title: Hermes status and local LLM connectivity check on pve.local
description: SSH command verified hermes agent model and tested direct chat to local server at port 8080
resource: agentmemory://observation/obs_mtg6ay5z_9f2f39e8eaa5
tags: ["local LLM inference", "Hermes agent", "GGUF model", "custom endpoint", "HTTP chat completions API", "commandrun"]
timestamp: 2026-08-30T18:59:05.203153+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local confirmed the hermes agent is configured with a Qwen2.5-14B Instruct GGUF model via a Custom endpoint provider. A follow-up direct chat request to the local server mimicking a gateway returned an empty or malformed response, causing a JSON decode failure when parsing the chat completion result, indicating the local LLM server may not be running or reachable on port 8080.

## Facts
- Hermes status reports Model: /home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Hermes status reports Provider: Custom endpoint
- Direct curl to http://127.0.0.1:8080/v1/chat/completions failed with json.decoder.JSONDecodeError: Expecting value (empty/invalid server response)
- Command ran via SSH on pve.local using venv at ~/.hermes/hermes-agent/venv/bin/hermes
- Exit code was 0 despite the Python JSON parse error

## Concepts
- local LLM inference
- Hermes agent
- GGUF model
- custom endpoint
- HTTP chat completions API

## Files
- `~/.hermes/hermes-agent/venv/bin/hermes`
- `/home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
