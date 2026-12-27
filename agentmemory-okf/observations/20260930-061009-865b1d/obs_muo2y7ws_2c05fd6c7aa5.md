---
type: CommandRun
title: Checked Prettier config and lint script in desktop app
description: Ran terminal commands from ~/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_muo2y7ws_2c05fd6c7aa5
tags: ["Prettier configuration", "ESLint lint script", "package.json scripts", "commandrun"]
timestamp: 2026-09-30T12:27:04.201986+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

The agent verified the linting and formatting setup in the desktop application by locating the Prettier config file and inspecting package.json scripts. This confirms ESLint is configured to lint src/ and electron/ directories, while no explicit format script was found.

## Facts
- Prettier config file found at ../../.prettierrc relative to the desktop app directory
- package.json line 62 defines the lint script as: "lint": "eslint src/ electron/",
- No "format" script entry appeared in the grep output
- The node_modules/.bin check for prettier/eslint binaries returned no visible results

## Concepts
- Prettier configuration
- ESLint lint script
- package.json scripts

## Files
- `~/.hermes/hermes-agent/apps/desktop/package.json`
- `~/.hermes/hermes-agent/.prettierrc`

_Importance: 3 · Confidence: 1_
