---
type: CommandRun
title: Verified memory provider changed to builtin in config.yaml
description: post_tool_call hook checking ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mtbkr9n3_f2e7a2515334
tags: ["memory provider configuration", "builtin provider", "agentmemory migration", "config.yaml", "commandrun"]
timestamp: 2026-08-27T13:44:50.316175+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to confirm the memory provider migration in ~/.hermes/config.yaml. The active config now uses provider: builtin (line 489), and the only remaining reference to provider: agentmemory is in a pre-update state snapshot backup, indicating the migration is complete in the live configuration.

## Facts
- memory.provider is now "builtin" at line 489 of ~/.hermes/config.yaml
- memory_enabled: true, write_approval: false, memory_char_limit: 4096, nudge_interval: 10, flush_min_turns: 6
- No remaining "provider: agentmemory" in active config.yaml
- Old "provider: agentmemory" only remains in backup snapshot ./state-snapshots/20260616-162211-pre-update/config.yaml:453

## Concepts
- memory provider configuration
- builtin provider
- agentmemory migration
- config.yaml

## Files
- `~/.hermes/config.yaml`
- `./state-snapshots/20260616-162211-pre-update/config.yaml`

_Importance: 5 · Confidence: 1_
