---
type: CommandRun
title: kilo condense help output shows CLI commands
description: Ran kilo condense --help and piped through grep/head
resource: agentmemory://observation/obs_mujttoac_d43e28807e15
tags: ["CLI help output", "kilo AI agent tool", "command-line interface", "commandrun"]
timestamp: 2026-09-27T13:00:30.897502+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 2
confidence: 1
---
# Summary

The user ran kilo condense --help to inspect the condense subcommand. The output revealed the full kilo CLI command list and version 7.5.14, but condense did not appear among the top-level commands, suggesting it may be a hidden, internal, or undocumented subcommand.

## Facts
- kilo CLI version 7.5.14
- Command completed with exit code 0
- Available kilo commands include: completion, acp, mcp, project (default TUI), attach, run, debug, auth, agent, upgrade, uninstall, serve, models, stats, export, import, github
- kilo auth has alias: providers
- kilo condense is not itself listed as a top-level command; help was invoked for it

## Concepts
- CLI help output
- kilo AI agent tool
- command-line interface

## Files
- `kilo`

_Importance: 2 · Confidence: 1_
