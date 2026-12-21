---
type: CommandRun
title: Inspect Hermes CLI command registry in commands.py
description: Ran grep to map command registration, routing, and executor references.
resource: agentmemory://observation/obs_mt2zcah5_df63a1144968
tags: ["Hermes CLI", "COMMAND_REGISTRY", "CommandDef", "slash_exec.EXECUTORS", "gateway routing", "cancel-handoff", "commandrun"]
timestamp: 2026-08-21T13:23:10.213323+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 3
confidence: 1
---
# Summary

The grep indexed the Hermes CLI command registry and related routing symbols. This helps locate where commands are defined, exposed, and dispatched without editing the registry blindly.

## Facts
- Target file: ~/.hermes/hermes-agent/hermes_cli/commands.py.
- The file defines COMMAND_REGISTRY as a list of CommandDef objects starting at line 142.
- Adding a command requires adding a CommandDef entry to COMMAND_REGISTRY.
- Functions/references include resolve_command, gateway_help_lines, and COMMAND_REGISTRY.
- Some command names map to a key in hermes_cli.slash_exec.EXECUTORS, described as a pure formatter.
- COMMAND_REGISTRY entries carry busy_policy, including "reject", and gateway_config_gate fields.
- Several low-frequency commands are routed through a gateway handler; a cancel-handoff path is referenced in gateway/platforms/base.py.

## Concepts
- Hermes CLI
- COMMAND_REGISTRY
- CommandDef
- slash_exec.EXECUTORS
- gateway routing
- cancel-handoff

## Files
- `~/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 3 · Confidence: 1_
