---
type: CommandRun
title: hermes CLI configuration help queried
description: Terminal command executed to inspect hermes moa configure and hermes config help
resource: agentmemory://observation/obs_muo2dvyc_5fd89a101e73
tags: ["CLI help", "Hermes Agent configuration", "command-line interface", "commandrun"]
timestamp: 2026-09-30T12:11:15.584085+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

The user ran help queries for two Hermes CLI commands to discover configuration management capabilities. `moa configure` handles preset creation/updating by name, while `hermes config` provides full configuration lifecycle management with nine subcommands. This information establishes how configuration is manipulated in the Hermes tooling ecosystem.

## Facts
- `hermes moa configure` accepts optional positional argument `name` (Preset name to create or update) with `-h, --help` option
- `hermes config` manages Hermes Agent configuration with subcommands: show, edit, get, set, unset, path, env-path, check, migrate
- Both commands support `-h, --help` flag
- Command completed with exit code 0 and no error

## Concepts
- CLI help
- Hermes Agent configuration
- command-line interface

## Files
- `hermes`

_Importance: 3 · Confidence: 1_
