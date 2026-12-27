---
type: CommandRun
title: Reproduce /route slash command error via minimal CLI
description: Slash worker reproduction emits unsupported quick command type
resource: agentmemory://observation/obs_mt4ioeyp_471bd6066947
tags: ["slash commands", "quick command", "HermesCLI", "commandrun"]
timestamp: 2026-08-22T15:12:14.783095+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A minimal HermesCLI instance under the develop profile reproduced the slash command path and emitted the unsupported quick command type message for /route. The terminal command itself completed successfully, confirming the error originates in CLI command processing rather than shell execution.

## Facts
- Command ran in ~/.hermes/hermes-agent with HERMES_HOME set to ~/.hermes/profiles/develop
- Minimal HermesCLI instance was created with model=None, compact=True, verbose=False
- cli.process_command('/route summarize this text') was invoked
- Output was "Quick command '/route' has unsupported type (supported: 'exec', 'alias')"
- Terminal exit code was 0

## Concepts
- slash commands
- quick command
- HermesCLI

_Importance: 5 · Confidence: 1_
