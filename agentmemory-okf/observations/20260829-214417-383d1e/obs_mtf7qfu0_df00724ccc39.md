---
type: CommandRun
title: Searched Hermes source for quick command discovery mechanism
description: Ran grep for quick_commands/quickCommand/quick-command in ~/.hermes
resource: agentmemory://observation/obs_mtf7qfu0_df00724ccc39
tags: ["quick command discovery", "Hermes agent source structure", "grep code search", "commandrun"]
timestamp: 2026-08-30T02:51:21.380472+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 2
confidence: 1
---
# Summary

The agent ran a terminal grep to determine how Hermes discovers quick commands, searching both hermes-agent/src and desktop directories for any references to quick_commands, quickCommand, or quick-command. The search produced no results, indicating either the feature is not implemented in those locations, uses different terminology, or lives elsewhere in the codebase. This matters because understanding command discovery is key to extending or modifying Hermes behavior.

## Facts
- Command: cd ~/.hermes; grep -rn "quick_commands|quickCommand|quick-command" hermes-agent/src desktop
- Search returned no matches — only the echo header printed, exit code 0
- Searched directories: hermes-agent/src and desktop under ~/.hermes
- Excluded .pyc files from results

## Concepts
- quick command discovery
- Hermes agent source structure
- grep code search

## Files
- `~/.hermes/hermes-agent/src`
- `~/.hermes/desktop`

_Importance: 2 · Confidence: 1_
