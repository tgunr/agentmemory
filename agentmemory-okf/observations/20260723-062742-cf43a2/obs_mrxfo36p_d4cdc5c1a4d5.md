---
type: CommandRun
title: Inspect Hermes compression configuration
description: Checking ~/.hermes/config.yaml for compression settings
resource: agentmemory://observation/obs_mrxfo36p_d4cdc5c1a4d5
tags: ["memory compression", "context window management", "configuration management", "Hermes config", "commandrun"]
timestamp: 2026-07-23T11:33:55.100293+00:00
source: agentmemory
session_id: 20260723_062742_cf43a2
importance: 5
confidence: 1
---
# Summary

The user inspected the Hermes configuration file to understand the memory compression parameters. These settings control how much information is preserved and what thresholds trigger compression during context management.

## Facts
- compression is enabled
- threshold is 0.5
- target_ratio is 0.2
- protect_last_n is 20
- protect_first_n is 3
- hygiene_hard_message_limit is 400
- codex_gpt55_autoraise is true

## Concepts
- memory compression
- context window management
- configuration management
- Hermes config

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
