---
type: CommandRun
title: Checked /optimize visibility in commands.catalog vs complete.slash RPC
description: Ran Python inspection in ~/.hermes to determine slash command exposure
resource: agentmemory://observation/obs_mtf83wli_68a44c02e02a
tags: ["commands.catalog RPC", "complete.slash RPC", "quick_commands", "SlashCommandCompleter", "skill command registration", "commandrun"]
timestamp: 2026-08-30T03:01:49.634401+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

Ran a Python snippet in ~/.hermes to verify whether /optimize appears in commands.catalog RPC separately from complete.slash. The investigation confirmed that complete.slash does not read quick_commands at all; visibility depends on whether a command is registered as a skill command. classify and optimize appear because they are skill commands, while route is hidden because it is not registered.

## Facts
- complete.slash ignores quick_commands entirely
- /classify shows because it is a registered skill command
- /optimize shows because it is a registered skill command
- /route is hidden because it is NOT a registered skill command

## Concepts
- commands.catalog RPC
- complete.slash RPC
- quick_commands
- SlashCommandCompleter
- skill command registration

## Files
- `~/.hermes`

_Importance: 5 · Confidence: 1_
