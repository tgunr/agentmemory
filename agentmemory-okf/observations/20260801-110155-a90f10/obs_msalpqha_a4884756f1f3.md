---
type: CommandRun
title: Configured Hermes AI llamacpp provider settings
description: Set API endpoint, model, and discovery flag for local llama.cpp backend
resource: agentmemory://observation/obs_msalpqha_a4884756f1f3
tags: ["Hermes CLI AI provider configuration", "llamacpp provider setup", "commandrun"]
timestamp: 2026-08-01T16:44:09.856751+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

Ran a series of hermes config set commands to point the llamacpp provider at a local llama.cpp server at 127.0.0.1:8081, disabled model discovery, set the default model to llama3.2:3b, and named the provider llama.cpp. All settings were persisted to /Users/davec/.hermes/profiles/ai/config.yaml and verified successfully via config get.

## Facts
- Hermes CLI binary located at ~/.local/bin/hermes
- Configured providers.llamacpp.api = http://127.0.0.1:8081/v1
- Configured providers.llamacpp.api_key = not-needed
- Configured providers.llamacpp.default_model = llama3.2:3b
- Configured providers.llamacpp.discover_models = false
- Configured providers.llamacpp.name = llama.cpp
- Config written to /Users/davec/.hermes/profiles/ai/config.yaml
- Verification output confirmed all five settings applied correctly
- Command exit code: 0

## Concepts
- Hermes CLI AI provider configuration
- llamacpp provider setup

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 5 · Confidence: 1_
