---
type: CommandRun
title: TypeScript type check failure
description: Attempted to run tsc in desktop app directory
resource: agentmemory://observation/obs_munz0kno_7bd70620d757
tags: ["TypeScript compilation", "dependency management", "tsc", "commandrun"]
timestamp: 2026-09-30T10:36:55.569875+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 5
confidence: 1
---
# Summary

The attempt to run a type check using the local TypeScript compiler failed because the node_modules directory or the tsc binary is missing. This suggests dependencies have not been installed in the desktop application directory.

## Facts
- Command executed: node_modules/.bin/tsc --noEmit -p tsconfig.json
- Error: node_modules/.bin/tsc: No such file or directory
- Working directory: ~/.hermes/hermes-agent/apps/desktop

## Concepts
- TypeScript compilation
- dependency management
- tsc

## Files
- `~/.hermes/hermes-agent/apps/desktop/tsconfig.json`

_Importance: 5 · Confidence: 1_
