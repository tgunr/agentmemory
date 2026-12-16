---
type: discovery
title: Explore Hermes home directory structure
description: Listing contents of ~/.hermes/ to identify configuration and metadata files
resource: agentmemory://observation/obs_mtk25t5e_b1a0c9c31c6a
tags: ["agent orchestration", "configuration management", "system identity", "hermes configuration", "discovery"]
timestamp: 2026-09-02T12:14:11.663401+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 5
confidence: 1
---
# Summary

The user explored the ~/.hermes directory to locate key orchestration and configuration files. This reveals the existence of SOUL.md for agent identity and config.yaml for system settings, which are critical for understanding the agent's environment.

## Facts
- The directory ~/.hermes/ contains core identity files: SOUL.md and AGENTS.md (located in hermes-agent/AGENTS.md).
- Global configuration is stored in ~/.hermes/config.yaml.
- There is a large number of config.yaml backups and corrupt files present.
- System state is managed via state.db (SQLite) and various JSON/YAML files.

## Concepts
- agent orchestration
- configuration management
- system identity
- hermes configuration

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/SOUL.md`
- `~/.hermes/hermes-agent/AGENTS.md`
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
