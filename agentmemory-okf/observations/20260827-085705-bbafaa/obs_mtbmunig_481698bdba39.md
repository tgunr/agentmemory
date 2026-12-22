---
type: file_edit
title: Fixed tq-stop quoting in Hermes config.yaml
description: Patched /Users/davec/.hermes/config.yaml via Python script and re-validated YAML
resource: agentmemory://observation/obs_mtbmunig_481698bdba39
tags: ["YAML quoting and escaping", "Hermes config.yaml quick commands", "Ollama model switching", "ollama-launch provider", "file_edit"]
timestamp: 2026-08-27T14:43:27.494664+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A terminal script patched the tq-stop quick command in ~/.hermes/config.yaml because its embedded double quotes made the YAML string malformed. It then re-parsed the whole file to confirm validity and verified the active model/provider (qwen3:14b via ollama-launch) and that the turboquant provider was removed.

## Facts
- Rewrote the tq-stop quick command so the inner string uses single quotes inside double quotes (was: echo "Ollama is the one server; unload a model with: ollama stop <model>")
- File re-parsed successfully with PyYAML yaml.safe_load after the edit
- model.default = qwen3:14b, provider = ollama-launch
- turboquant provider confirmed removed from providers section
- tq14 quick command is: bash ~/.hermes/scripts/ollama-switch.sh qwen3:14b

## Concepts
- YAML quoting and escaping
- Hermes config.yaml quick commands
- Ollama model switching
- ollama-launch provider

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
