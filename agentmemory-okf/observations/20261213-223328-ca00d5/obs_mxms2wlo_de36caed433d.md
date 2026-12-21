---
type: CommandRun
title: Grep model settings across Hermes profile configs
description: Located model configuration entries in ~/.hermes/profiles/*/config.yaml
resource: agentmemory://observation/obs_mxms2wlo_de36caed433d
tags: ["Hermes profiles", "model configuration", "default_model", "Ollama models", "kilo-auto/efficient", "commandrun"]
timestamp: 2026-12-14T04:34:07.884821+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 3
confidence: 1
---
# Summary

The agent inspected model configuration in the Hermes profile config files to compare model assignments across profiles. Only the ai and cc profiles matched "model:" lines, revealing per-profile default_model values and kilo-auto/efficient entries. This confirms the profile layout and model routing setup.

## Facts
- Command: grep -rn "model:" ~/.hermes/profiles/*/config.yaml, then ls ~/.hermes/profiles
- Profiles directory contains: ai, cc, default, designer, ollama, systems, worker
- ~/.hermes/profiles/ai/config.yaml: line 1 "model:", line 10 default_model: system, line 18 default_model: qwen3:14b, line 36 default_model: codestral:latest, line 88 model: kilo-auto/efficient, line 93 model: kilo-auto/efficient, line 100 model: ''
- ~/.hermes/profiles/cc/config.yaml: line 1 "model:", line 10 default_model: qwen2.5-coder:14b, line 100 model: qwen3:4B
- Command exited 0 with no errors (duration 63ms)

## Concepts
- Hermes profiles
- model configuration
- default_model
- Ollama models
- kilo-auto/efficient

## Files
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`

_Importance: 3 · Confidence: 1_
