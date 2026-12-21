---
type: file_write
title: Created ollama-switch.sh helper script
description: Replaces retired tq_switch.sh for loading Ollama models into RAM
resource: agentmemory://observation/obs_mtbmtrgv_f4f9ebda80cc
tags: ["Ollama model management", "bash scripting", "local LLM server API integration", "file_write"]
timestamp: 2026-08-27T14:42:45.965404+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A bash helper script was written to switch the single Ollama server to a specified model size by sending a generate request to the local Ollama API and confirming the model appears in the tags list. This replaces the retired tq_switch.sh, reflecting that Ollama is now the persistent server rather than something started and stopped per switch. The script provides feedback on whether the model loaded successfully or needs to be pulled.

## Facts
- Wrote 739 bytes to /Users/davec/.hermes/scripts/ollama-switch.sh
- Script accepts a model name argument and loads it via curl POST to http://127.0.0.1:11434/api/generate
- Verifies model availability using curl GET to http://127.0.0.1:11434/api/tags
- Replaces old tq_switch.sh which previously tore Ollama down; Ollama is now THE server
- Linter status skipped; no linter configured for .sh files

## Concepts
- Ollama model management
- bash scripting
- local LLM server API integration

## Files
- `/Users/davec/.hermes/scripts/ollama-switch.sh`

_Importance: 5 · Confidence: 1_
