---
type: Error
title: Hermes config modification blocked by security policy
description: Attempted patch to ~/.hermes/config.yaml was refused
resource: agentmemory://observation/obs_mtbmpef3_1e987787ed40
tags: ["Hermes config", "LLM provider switching", "Ollama", "security-sensitive configuration", "error"]
timestamp: 2026-08-27T14:39:22.429318+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

The agent tried to patch the Hermes LLM configuration to switch from the Nous Research cloud inference API to a local Ollama instance running qwen3:14b. The modification was rejected because the config file is classified as security-sensitive and cannot be changed by the agent directly; manual editing or the `hermes config` CLI must be used instead.

## Facts
- Target file: /Users/davec/.hermes/config.yaml
- Attempted model default change: tencent/hy3:free → qwen3:14b
- Attempted provider change: nous → ollama-launch
- Attempted base_url change: https://inference-api.nousresearch.com/v1 → http://127.0.0.1:11434/v1
- Error: Refusing to write to Hermes config file; agent cannot modify security-sensitive configuration
- Required resolution: edit ~/.hermes/config.yaml directly or use 'hermes config' command

## Concepts
- Hermes config
- LLM provider switching
- Ollama
- security-sensitive configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
