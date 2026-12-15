---
type: discovery
title: View Skill: local-model-providers
description: Documentation for configuring local OpenAI-compatible inference servers
resource: agentmemory://observation/obs_mul6fyzm_2e45a0cd3b53
tags: ["local-inference", "OpenAI-compatible API", "Apple Foundation Models (AFM)", "fm CLI", "Hermes configuration", "discovery"]
timestamp: 2026-09-28T11:41:32.768829+00:00
source: agentmemory
session_id: 20260928_064036_be4be4
importance: 3
confidence: 1
---
# Summary

The user retrieved the 'local-model-providers' skill documentation. This provides instructions on how to connect Hermes to local inference engines like Apple's `fm` CLI and other OpenAI-compatible servers.

## Facts
- Supports Apple Foundation Models (AFM 3) via `fm serve` on macOS 27+
- Compatible with llama.cpp, vLLM, and other OpenAI-compatible servers
- Hermes configuration requires setting `api` and `api_key` under the `providers.` key in `~/.hermes/config.yaml`
- `fm serve` defaults to a specific port; using `--port 8001` is recommended to avoid conflicts
- `hermes config set` command has a pitfall: it stores lists as literal strings instead of YAML lists

## Concepts
- local-inference
- OpenAI-compatible API
- Apple Foundation Models (AFM)
- fm CLI
- Hermes configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
