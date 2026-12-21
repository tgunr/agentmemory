---
type: CommandRun
title: Inspected Hermes agent configuration
description: Read the first 60 lines of ~/.hermes/config.yaml from the hermes-agent directory
resource: agentmemory://observation/obs_mvw8azfs_af71893b05ba
tags: ["Hermes agent configuration", "YAML config", "auxiliary model routing", "approval settings", "personality presets", "Home Assistant core installation", "commandrun"]
timestamp: 2026-10-31T09:58:49.573487+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 3
confidence: 1
---
# Summary

The agent ran a sed command to inspect the first 60 lines of the Hermes configuration. The output reveals core setup, agent behavior limits, approval behavior, and auxiliary model routing. This is useful for understanding current runtime defaults and model choices.

## Facts
- The command exited with code 0 and showed _config_version: 52.
- homeassistant is listed in both _left_core_installed and _left_core_scoped.
- Agent settings include api_max_retries 3, max_turns 100, reasoning_effort high, tool_use_enforcement auto, and verify_on_stop false.
- Approvals mode is smart with timeout 600; cron_mode is deny and destructive_slash_confirm is false.
- Auxiliary approval uses provider kilocode and model kilo-auto/efficient; compression uses kilo-auto/small with context_length 128000.
- The config defines hype, kawaii, and surfer personality presets.

## Concepts
- Hermes agent configuration
- YAML config
- auxiliary model routing
- approval settings
- personality presets
- Home Assistant core installation

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
