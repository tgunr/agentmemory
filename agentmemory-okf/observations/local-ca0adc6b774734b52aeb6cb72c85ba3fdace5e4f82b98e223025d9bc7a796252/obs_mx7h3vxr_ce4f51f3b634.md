---
type: FileRead
title: Read Hermes configuration file
description: Inspecting ~/.hermes/config.yaml for agent settings
resource: agentmemory://observation/obs_mx7h3vxr_ce4f51f3b634
tags: ["agent configuration", "YAML configuration", "model provider", "context window", "fileread"]
timestamp: 2026-12-03T11:30:25.263466+00:00
source: agentmemory
session_id: local-ca0adc6b774734b52aeb6cb72c85ba3fdace5e4f82b98e223025d9bc7a796252
importance: 5
confidence: 1
---
# Summary

The user executed a terminal command to locate and read the Hermes configuration file. This reveals the underlying agent architecture, including model providers, timeouts, and personality settings.

## Facts
- Config version is 54
- Agent model provider is kilocode with several auxiliary models (kilo-auto/efficient, kilo-auto/small, kilo-auto/free)
- Personalities defined: hype, kawaii, surfer
- Context length is set to 262144
- Approval mode is set to "smart"

## Concepts
- agent configuration
- YAML configuration
- model provider
- context window

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
