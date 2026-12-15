---
type: Search
title: Search for command execution patterns
description: Scanning shared source for shell and slash command implementations
resource: agentmemory://observation/obs_mufmahv6_b8fd1b97f4da
tags: ["shell execution", "slash commands", "command parsing", "gateway contract", "TypeScript interfaces", "search"]
timestamp: 2026-09-24T14:18:34.093691+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

The search identified the contract definitions for shell and slash command execution within the gateway. This reveals how the agent handles command-line style inputs and shell execution interfaces.

## Facts
- Found `ShellExecParams` and `ShellExecResult` interfaces in `gateway-contract.generated.ts`
- The `shell.exec` command is defined as a tool for running non-dangerous shell commands
- The `slash.exec` command is used to execute slash commands against a session's worker
- `slash.ts` contains `parseSlashCommand` which uses a regex `SLASH_PARTS_RE` for command parsing

## Concepts
- shell execution
- slash commands
- command parsing
- gateway contract
- TypeScript interfaces

## Files
- `~/.hermes/hermes-agent/apps/shared/src/gateway-contract.generated.ts`
- `~/.hermes/hermes-agent/apps/shared/src/slash.ts`

_Importance: 5 · Confidence: 1_
