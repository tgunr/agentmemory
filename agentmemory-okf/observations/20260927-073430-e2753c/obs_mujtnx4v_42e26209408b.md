---
type: Search
title: Locate kilo installation and search for condense references
description: Explored kilo binary and global node_modules
resource: agentmemory://observation/obs_mujtnx4v_42e26209408b
tags: ["kilo installation path", "global node_modules", "nvm", "search"]
timestamp: 2026-09-27T12:56:02.427366+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 2
confidence: 1
---
# Summary

Searched the kilo binary for condense-related identifiers and inspected node_modules locations to find where kilo is installed. No condense references were found in the binary; kilo is installed globally under @kilocode in the nvm-managed node_modules directory.

## Facts
- Grep for "condense[A-Za-z]*" in ~/.local/bin/kilo returned no matches
- ~/.local/lib/node_modules is empty or missing
- Global npm root is /Users/davec/.nvm/versions/node/v20.19.1/lib/node_modules
- @kilocode package found in global node_modules

## Concepts
- kilo installation path
- global node_modules
- nvm

## Files
- `~/.local/bin/kilo`

_Importance: 2 · Confidence: 1_
