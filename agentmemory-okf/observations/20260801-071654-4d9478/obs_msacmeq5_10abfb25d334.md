---
type: Error
title: Failed to update Ollama profile config
description: Attempted to modify Hermes configuration via patch tool
resource: agentmemory://observation/obs_msacmeq5_10abfb25d334
tags: ["configuration security policy", "Hermes config", "ollama profile", "error"]
timestamp: 2026-08-01T12:29:38.186137+00:00
source: agentmemory
session_id: 20260801_071654_4d9478
importance: 5
confidence: 1
---
# Summary

The agent attempted to update the Ollama profile model list in the Hermes config, but the operation was blocked by a security policy. The user/agent must use the 'hermes config' command or manual editing of ~/.hermes/config.yaml instead.

## Facts
- Target file: /Users/davec/.hermes/profiles/ollama/config.yaml
- Attempted change: Removed qwen3-coder-python:128k from model list
- Error: Permission denied for security-sensitive configuration files

## Concepts
- configuration security policy
- Hermes config
- ollama profile

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 5 · Confidence: 1_
