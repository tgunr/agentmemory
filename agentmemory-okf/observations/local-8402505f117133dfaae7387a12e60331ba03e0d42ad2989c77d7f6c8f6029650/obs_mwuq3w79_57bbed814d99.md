---
type: CommandRun
title: Checking locally available Ollama models via localhost API
description: Terminal command: sleep 60, then curl the Ollama /api/tags endpoint on port 11434 and grep model names
resource: agentmemory://observation/obs_mwuq3w79_57bbed814d99
tags: ["Ollama API", "/api/tags endpoint", "local LLM model registry", "curl HTTP health check", "commandrun"]
timestamp: 2026-11-24T13:21:21.861326+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 2
confidence: 1
---
# Summary

A diagnostic terminal call was made to enumerate models installed in a local Ollama instance on 127.0.0.1:11434. The empty grep result suggests either no models were pulled or the API did not respond with model data, which may indicate the service was not running or had no locally registered models.

## Facts
- Command slept 60 seconds before querying http://127.0.0.1:11434/api/tags, the default Ollama API port
- Output was piped through grep to extract JSON fields matching 'name' and head -20 to limit results
- Command exited with code 0 but returned empty output — no model names were listed
- Execution took about 112829 ms (~113 seconds) with no error reported

## Concepts
- Ollama API
- /api/tags endpoint
- local LLM model registry
- curl HTTP health check

_Importance: 2 · Confidence: 1_
