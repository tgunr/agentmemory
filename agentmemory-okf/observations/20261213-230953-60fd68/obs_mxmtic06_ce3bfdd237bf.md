---
type: CommandRun
title: Analyze Hermes spawn-ledger.json
description: Analyzing process distribution in ~/.hermes
resource: agentmemory://observation/obs_mxmtic06_ce3bfdd237bf
tags: ["process orchestration", "hermes ledger", "mcp-helper", "spawn-ledger.json", "commandrun"]
timestamp: 2026-12-14T05:14:07.302857+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The user executed a Python script to parse the Hermes spawn ledger. This reveals the current state of spawned processes, showing a high frequency of empty profile/machine configurations and identifying the specific command used for the mcp-helper.

## Facts
- The first entry in spawn-ledger.json shows a process with PID 92436 for 'mcp-helper' running via bunx @dhravya/apple-mcp@latest.
- Most active profile/machine combination is ('', '') with 56 occurrences.
- One entry exists for ('', '127.0.0.1').

## Concepts
- process orchestration
- hermes ledger
- mcp-helper
- spawn-ledger.json

## Files
- `~/.hermes/spawn-ledger.json`

_Importance: 4 · Confidence: 1_
