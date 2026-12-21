---
type: CommandRun
title: Set Hermes llama.cpp context length to 65536
description: Terminal command to update AI provider config
resource: agentmemory://observation/obs_msalqvp7_1a79a4e0a397
tags: ["LLM context window", "AI provider configuration", "Hermes CLI", "llama.cpp", "commandrun"]
timestamp: 2026-08-01T16:45:03.341938+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

The user ran a Hermes CLI command to set the llama.cpp context length to 65536 tokens in the AI configuration profile. The change was successfully applied to the config.yaml file, increasing the context window for the llama.cpp provider.

## Facts
- Command: ~/.local/bin/hermes config set providers.llamacpp.context_length '65536' --force
- Output: ✓ Set providers.llamacpp.context_length = 65536 in /Users/davec/.hermes/profiles/ai/config.yaml
- Exit code: 0
- Config file path: /Users/davec/.hermes/profiles/ai/config.yaml

## Concepts
- LLM context window
- AI provider configuration
- Hermes CLI
- llama.cpp

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 4 · Confidence: 1_
