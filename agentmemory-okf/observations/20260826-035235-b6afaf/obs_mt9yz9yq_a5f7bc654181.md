---
type: FileRead
title: Read Hermes config.yaml lines 595-644
description: Viewing hermes profile configuration including exec commands, security, cron, and kanban sections
resource: agentmemory://observation/obs_mt9yz9yq_a5f7bc654181
tags: ["YAML configuration", "Hermes CLI profile", "AgentMemory exec commands", "TurboQuant MLX model switching", "fileread"]
timestamp: 2026-08-26T10:47:26.253589+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

Read a portion of the Hermes profile config.yaml to inspect configured shell commands and service settings. The visible section includes AgentMemory integration via am.py, TurboQuant MLX model switching scripts, session reset, and security/cron/kanban configuration blocks. The file is larger than the read window, so only lines 595-644 of 1006 were captured.

## Facts
- Path: /Users/davec/.hermes/profiles/ollama/config.yaml (1006 total lines, 24836 bytes)
- Lines 595-644 show exec commands for am.py (AgentMemory search/query), llamacpp-swap, tq14/tq27/tq08 turboquant MLX switching, tq08-stop, and hermes session reset
- Security section: hooks_auto_accept false, redact_secrets true, tirith_enabled true, allow_private_urls false, allow_lazy_installs true
- Cron/chronos configured with nousresearch portal URL; kanban dispatch enabled with 60s interval and failure limit 2
- Read truncated at line 644; continuation available at offset 645

## Concepts
- YAML configuration
- Hermes CLI profile
- AgentMemory exec commands
- TurboQuant MLX model switching

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 2 · Confidence: 1_
