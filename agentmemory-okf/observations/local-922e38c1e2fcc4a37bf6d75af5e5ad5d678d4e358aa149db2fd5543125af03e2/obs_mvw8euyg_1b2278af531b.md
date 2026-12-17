---
type: CommandRun
title: Inspect Hermes compression configuration
description: Checking ~/.hermes/config.yaml for memory management settings
resource: agentmemory://observation/obs_mvw8euyg_1b2278af531b
tags: ["memory compression", "token management", "configuration management", "Hermes config", "commandrun"]
timestamp: 2026-10-31T10:01:50.387549+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

The user executed a grep command to inspect the 'compression' section of the Hermes configuration file. This reveals the active parameters for how the system handles token compaction and memory management.

## Facts
- compression is enabled
- codex_responses_compact_threshold is set to 200,000
- target_ratio is 0.2
- threshold is 0.7
- protect_first_n is 3 and protect_last_n is 20

## Concepts
- memory compression
- token management
- configuration management
- Hermes config

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
