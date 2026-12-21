---
type: CommandRun
title: Hermes LLM configuration retrieved via terminal
description: Queried model.provider, model.default, and providers.ollama.api in /Users/davec/jo
resource: agentmemory://observation/obs_mxk25iep_a9a0646dfb2d
tags: ["LLM provider configuration", "Ollama API", "Hermes config", "local LLM inference", "commandrun"]
timestamp: 2026-12-12T06:52:47.089350+00:00
source: agentmemory
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
importance: 5
confidence: 1
---
# Summary

A terminal command queried the Hermes configuration for the LLM provider, default model, and Ollama API endpoint. Results confirm Ollama is the provider using a Gemma 4-12B uncensored model served locally at http://127.0.0.1:11434/v1. This establishes the local LLM inference backend configuration for the project.

## Facts
- model.provider = ollama
- model.default = satgeze/gemma4-12b-uncensored-1.5m:latest
- providers.ollama.api = http://127.0.0.1:11434/v1
- Command ran with HERMES_HOME=/Users/davec/jo, cwd=/Users/davec/jo, exit code 0
- Duration 6548ms, no error

## Concepts
- LLM provider configuration
- Ollama API
- Hermes config
- local LLM inference

## Files
- `/Users/davec/jo`

_Importance: 5 · Confidence: 1_
