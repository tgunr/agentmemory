---
type: Error
title: Memory write rejected — exceeds 4,096 char limit
description: memory tool batch replace failed: 4,495/4,096 chars
resource: agentmemory://observation/obs_mtoaar35_2ce8a2a9dd67
tags: ["memory character limit", "Ollama launchd configuration", "error"]
timestamp: 2026-09-05T11:13:03.880076+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 3
confidence: 1
---
# Summary

The memory engine rejected a batch write containing an Ollama configuration update because total memory size would exceed 4,096 character limit. The replacement text described launchd agent com.davec.ollama-lan, exec requirements for start-ollama.sh, and environment variables, but no entries could be removed to make room in this attempt.

## Facts
- Attempted to replace Ollama entry with detailed launchd/start-ollama.sh configuration
- New content specified com.davec.ollama-lan agent, exec pattern without trailing &, env vars OLLAMA_HOST/KEEP_ALIVE/MODELS
- Memory would reach 4,495/4,096 chars — over limit
- Instruction: remove or shorten entries in same batch, then retry

## Concepts
- memory character limit
- Ollama launchd configuration

## Files
- `memory store`

_Importance: 3 · Confidence: 1_
