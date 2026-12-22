---
type: CommandRun
title: Switched default LLM model from kilo-auto/efficient to kilo-auto/free
description: Modified ~/.hermes/profiles/worker/config.yaml via Python script
resource: agentmemory://observation/obs_muqo4kjz_df9bee7aca20
tags: ["YAML configuration editing", "LLM model switching", "config.yaml", "commandrun"]
timestamp: 2026-10-02T07:55:24.813084+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

A Python script used regex to replace kilo-auto/efficient with kilo-auto/free in two locations within the top-level model: block and providers: block of profiles/worker/config.yaml, then verified the file still parses as valid YAML and printed the resulting configuration values.

## Facts
- Changed model.default from kilo-auto/efficient to kilo-auto/free
- Changed providers.kilocode.default_model from kilo-auto/efficient to kilo-auto/free
- Both replacements succeeded (changed: True True)
- YAML parsed successfully after edits
- Final model config: base_url=https://api.kilo.ai/api/gateway, default=kilo-auto/free, ollama_num_ctx=65536, provider=kilocode

## Concepts
- YAML configuration editing
- LLM model switching
- config.yaml

## Files
- `profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
