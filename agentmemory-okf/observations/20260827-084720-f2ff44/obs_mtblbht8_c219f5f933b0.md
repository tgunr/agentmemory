---
type: CommandRun
title: Hermes config CLI help shows unset for removing values
description: Checking how to remove BlueBubbles platform configuration via Hermes CLI
resource: agentmemory://observation/obs_mtblbht8_c219f5f933b0
tags: ["Hermes Agent configuration CLI", "CLI subcommands", "unset configuration value", "BlueBubbles platform configuration", "commandrun"]
timestamp: 2026-08-27T14:00:34.025451+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 2
confidence: 1
---
# Summary

The agent checked the Hermes Agent configuration CLI help to determine whether a delete command exists for removing platform settings. The output shows unset removes configuration values and no delete subcommand is listed, making unset the likely mechanism. This informs removing BlueBubbles platform configuration instead of only disabling it.

## Facts
- Ran Hermes config help using ~/.hermes/hermes-agent/.venv/bin/python -m hermes_cli.main config --help.
- The help output lists config subcommands: show, edit, get, set, unset, path, env-path, check, and migrate.
- unset is described as Remove a configuration value; no delete subcommand is shown.
- The command completed with exit code 0.

## Concepts
- Hermes Agent configuration CLI
- CLI subcommands
- unset configuration value
- BlueBubbles platform configuration

_Importance: 2 · Confidence: 1_
