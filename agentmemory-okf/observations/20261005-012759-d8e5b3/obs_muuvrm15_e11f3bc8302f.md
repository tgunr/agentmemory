---
type: discovery
title: Ollama registry parse returns 0 entries; 100 models installed
description: Comparison of models.yaml ollama-launch block against installed Ollama tags appears invalid due to failed parsing
resource: agentmemory://observation/obs_muuvrm15_e11f3bc8302f
tags: ["Ollama model registry", "model selection routing", "YAML block parsing", "regex parsing failure", "model-selection-routing", "ollama-launch", "discovery"]
timestamp: 2026-10-05T06:40:21.829660+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

An execute_code script compared the ollama-launch registry block in models.yaml to the 100 locally installed Ollama models. The registry regex matched zero entries, making the comparison inconclusive and suggesting a parsing bug (indentation or line-ending mismatch) rather than an actual absence of registry entries. Several installed capable models (gpt-oss, devstral, exaone-deep, deepseek-r1, codestral, deepseek-coder-v2, qwen3) are candidates that the registry may need to cover once parsing is fixed.

## Facts
- Installed models loaded from /tmp/tags.json: 100 entries; names normalized by adding bare-name variants without :latest and the tag-less prefix
- Registry parsed from models.yaml: block extracted between "  ollama-launch:\n" and "\n  kilocode:"
- Regex ^    ([^\s#][^:]*):\s*$ extracted 0 registry names, so overlap was 0
- The zero overlap is likely a regex/indentation artifact rather than a true empty registry; parsing must be verified
- Installed candidates the registry apparently ignores: gpt-oss:latest, devstral:latest, exaone-deep:32b, deepseek-r1:14b, codestral:latest, deepseek-coder-v2:16b, qwen3:0.6b (gemma3:4b was not installed)
- Script exited 0, kernel reused in session mode, execution count 8

## Concepts
- Ollama model registry
- model selection routing
- YAML block parsing
- regex parsing failure
- model-selection-routing
- ollama-launch

## Files
- `/tmp/tags.json`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/models.yaml`

_Importance: 5 · Confidence: 1_
