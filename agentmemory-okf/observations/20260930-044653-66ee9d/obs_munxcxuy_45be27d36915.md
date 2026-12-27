---
type: CommandRun
title: Hermes CLI help output extracted (lines 60-120)
description: execute_code ran hermes --help via terminal tool
resource: agentmemory://observation/obs_munxcxuy_45be27d36915
tags: ["CLI help", "command-line interface", "Hermes Agent", "oneshot mode", "config.yaml overrides", "commandrun"]
timestamp: 2026-09-30T09:50:33.319689+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 3
confidence: 1
---
# Summary

Executed Python code via the hermes_tools terminal wrapper to print lines 60-120 of hermes --help. The output reveals the Hermes Agent CLI's subcommand inventory and global flags, including oneshot mode for scripting, model/provider/reasoning overrides, session resume, and usage reporting. This information matters for understanding how to drive Hermes programmatically and how its configuration layer interacts with CLI overrides.

## Facts
- Subcommands listed: pets, journey, memory, tools, computer-use, mcp, sessions, insights, usage, monitoring, claw, vault, update, uninstall, acp, profile, completion, dashboard, serve, desktop (gui), logs, prompt-size
- Global options include: -h/--help, --version/-V, -z/--oneshot PROMPT, --usage-file PATH, -m/--model MODEL, --provider PROVIDER, --reasoning LEVEL, -t/--toolsets TOOLSETS, --resume/-r SESSION, --no-restore-cwd, --in DIR
- -z/--oneshot prints only final response text, auto-bypasses approvals, intended for scripts/pipes; --usage-file writes JSON cost/token report even on failure
- --reasoning accepts: none, minimal, low, medium, high, xhigh, max, ultra; overrides agent.reasoning_effort in config.yaml for this run only
- --provider persistent value lives in config.yaml under model.provider; changed via hermes setup or editing the file
- --resume is workspace-scoped; --in DIR changes directory before starting/resuming and pairs with --resume latest or -c

## Concepts
- CLI help
- command-line interface
- Hermes Agent
- oneshot mode
- config.yaml overrides

## Files
- `hermes CLI`

_Importance: 3 · Confidence: 1_
