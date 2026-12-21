---
type: CommandRun
title: Global @kilocode npm directory not found
description: Terminal command attempted to list globally installed @kilocode packages
resource: agentmemory://observation/obs_mujto107_8f7b052e9ad0
tags: ["npm global packages", "nvm Node version management", "@kilocode npm scope", "commandrun"]
timestamp: 2026-09-27T12:56:07.442612+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 2
confidence: 1
---
# Summary

The agent ran a shell command to inspect globally installed packages under the @kilocode npm scope, but the target directory does not exist on this machine. This indicates @kilocode is not installed globally in the active nvm Node environment, or the global npm root differs from expectations.

## Facts
- Command: G="$(npm root -g)/@kilocode"; ls "$G"; BIN=$(ls "$G" | head -1); ls "$G/$BIN" | head
- npm root -g resolved to /Users/davec/.nvm/versions/node/v20.19.1/lib/node_modules
- Directory /Users/davec/.nvm/versions/node/v20.19.1/lib/node_modules/@kilocode does not exist
- Exit code was 0 despite ls reporting "No such file or directory" three times
- System user is davec, Node version v20.19.1 managed by nvm

## Concepts
- npm global packages
- nvm Node version management
- @kilocode npm scope

## Files
- `/Users/davec/.nvm/versions/node/v20.19.1/lib/node_modules/@kilocode`

_Importance: 2 · Confidence: 1_
