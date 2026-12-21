---
type: Search
title: Located slash_exec command handler definitions
description: Searched hermes_cli and hermes_gateway for EXECUTORS and slash.exec references
resource: agentmemory://observation/obs_mt2zdbsz_489a00c64532
tags: ["slash_exec", "EXECUTORS registry", "command dispatch", "search"]
timestamp: 2026-08-21T13:23:58.590846+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

Searched the hermes-agent codebase for command execution handler definitions. Found that slash_exec.py centralizes the EXECUTORS registry and get_executor lookup, referenced by cli_commands_mixin.py and commands.py. The gateway directory has no handler files and no matching slash.exec patterns, suggesting command execution lives in the CLI layer rather than the gateway.

## Facts
- hermes_cli/cli_commands_mixin.py lines 803 and 2343 import CommandContext and execute_command from hermes_cli.slash_exec
- hermes_cli/slash_exec.py defines EXECUTORS dict at line 249 and get_executor function at line 264
- hermes_cli/commands.py line 122 references EXECUTORS as a key naming mechanism for pure formatters
- No handler files found under hermes_gateway/handlers/
- No slash.exec or command.dispatch matches found in hermes_gateway directory

## Concepts
- slash_exec
- EXECUTORS registry
- command dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/slash_exec.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 5 · Confidence: 1_
