---
type: CommandRun
title: hermes memory CLI help output and invalid okf subcommand
description: Terminal inspection of hermes memory and okf subcommands
resource: agentmemory://observation/obs_mu73l0sr_e9c295ba1a51
tags: ["CLI help", "memory provider plugins", "hermes memory", "mixed sys.modules", "commandrun"]
timestamp: 2026-09-18T15:12:43.081561+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 3
confidence: 1
---
# Summary

The user executed hermes memory --help and hermes okf --help via terminal. The memory CLI manages external memory provider plugins with seven available providers and four subcommands, while built-in memory files remain always active. The okf subcommand does not exist. A system warning indicates running gateways may be serving pre-update code after a hermes update and require restart.

## Facts
- hermes memory supports subcommands: setup, status, off, reset
- External memory providers: honcho, openviking, mem0, hindsight, holographic, retaindb, byterover
- Only one external provider active at a time; built-in MEMORY.md and USER.md memory always active
- hermes okf is not a valid hermes command
- Warning: prior hermes update did not restart gateways; mixed sys.modules may serve stale code

## Concepts
- CLI help
- memory provider plugins
- hermes memory
- mixed sys.modules

## Files
- `MEMORY.md`
- `USER.md`

_Importance: 3 · Confidence: 1_
