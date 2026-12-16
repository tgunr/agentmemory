---
type: discovery
title: Environment Inspection: Himalaya and Hermes Configuration
description: Checking existence of himalaya CLI and ~/.hermes profile structures
resource: agentmemory://observation/obs_mtblbjou_a36dd031e37f
tags: ["CLI tool discovery", "configuration management", "user profiles", "hermes profiles", "discovery"]
timestamp: 2026-08-27T14:00:36.459994+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_090007
importance: 3
confidence: 1
---
# Summary

The user inspected the system environment to locate the himalaya CLI and verify the structure of the Hermes configuration directory. This confirms the availability of specific agent profiles and the location of the main configuration files.

## Facts
- himalaya CLI is installed at /opt/homebrew/bin/himalaya
- Himalaya configuration exists at ~/.config/himalaya/config.toml
- Hermes directory ~/.hermes contains multiple profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- Numerous config.yaml backups and state.db files exist in ~/.hermes

## Concepts
- CLI tool discovery
- configuration management
- user profiles
- hermes profiles

## Files
- `/opt/homebrew/bin/himalaya`
- `~/.config/himalaya/config.toml`
- `~/.hermes/profile.yaml`
- `~/.hermes/profiles`

_Importance: 3 · Confidence: 1_
