---
type: FileRead
title: Read shell script for Qwen3 model extension
description: Analyzing script to increase context window for Ollama models
resource: agentmemory://observation/obs_msak1bu9_602c9cd29e08
tags: ["Ollama model customization", "Context window expansion", "Modelfile", "Qwen3", "LLM context length", "fileread"]
timestamp: 2026-08-01T15:57:11.555053+00:00
source: agentmemory
session_id: 20260801_105601_c81646
importance: 5
confidence: 1
---
# Summary

I read the shell script used to extend Qwen3 models with 128K context for Hermes compatibility. This is a crucial step for ensuring the models can handle large context requirements in the troubleshooting workflow.

## Facts
- The script 'extend-qwen3-models.sh' creates new Ollama models with a 128K context window (131072 tokens).
- It targets qwen3:0.6b, 1.7b, 4b, 14b, and latest tags.
- It uses a temporary Modelfile at /tmp/qwen3-extend to perform the 'ollama create' operations.
- Post-script steps involve configuring Hermes context length and disabling model discovery.

## Concepts
- Ollama model customization
- Context window expansion
- Modelfile
- Qwen3
- LLM context length

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/ollama-provider-troubleshooting/scripts/extend-qwen3-models.sh`

_Importance: 5 · Confidence: 1_
