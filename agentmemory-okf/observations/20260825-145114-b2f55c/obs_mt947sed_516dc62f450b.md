---
type: discovery
title: Model Reference Audit
description: Checking model identifier usage in config files and backups
resource: agentmemory://observation/obs_mt947sed_516dc62f450b
tags: ["model identifier audit", "configuration management", "grep search", "Qwen models", "discovery"]
timestamp: 2026-08-25T20:26:15.298091+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

The user audited where specific model identifiers (Qwen2.5 and Qwen3 variants) are referenced within the Hermes profile configurations and the turboquant switch script. The audit revealed that Qwen2.5 models are largely present only in historical backups or logs, while Qwen3 models are the ones currently active in the configuration files.

## Facts
- Qwen3-14B has 1 active configuration reference.
- Qwen3.8-27B has 4 active configuration references.
- Qwen2.5-14B-Instruct and Qwen2.5-Coder-14B have 0 active configuration references in targeted files.
- Most Qwen2.5 references are located in backup files (.bak), session request dumps, or documentation files rather than active configurations.

## Concepts
- model identifier audit
- configuration management
- grep search
- Qwen models

## Files
- `/Users/davec/.hermes/profiles/*/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
