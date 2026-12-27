---
type: CommandRun
title: Checked Hermes CLI help and uplauncher availability
description: Ran hermes --help and searched for uplauncher binary
resource: agentmemory://observation/obs_mt9wxy0p_263f7c039f14
tags: ["Hermes CLI", "uplauncher", "commandrun"]
timestamp: 2026-08-26T09:50:24.887227+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

The command verified the Hermes Agent CLI is available with its full subcommand surface and confirmed that the `uplauncher` utility is not installed in any of the searched locations. This establishes that any workflow depending on uplauncher must install or locate it separately.

## Facts
- Hermes CLI is installed and exposes many subcommands including chat, model, setup, gateway, skills, etc.
- `hermes setup` supports non-interactive, reset, reconfigure, quick, and portal flags plus sections: model, tts, terminal, gateway, tools, telemetry, agent
- uplauncher binary was not found in PATH, ~/.hermes/bin, or ~/.local/bin

## Concepts
- Hermes CLI
- uplauncher

_Importance: 3 · Confidence: 1_
