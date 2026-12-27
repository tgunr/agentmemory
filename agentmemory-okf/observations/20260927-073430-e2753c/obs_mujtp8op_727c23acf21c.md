---
type: CommandRun
title: Inspected Kilocode CLI installed package layout
description: Explored ~/.local/lib/node_modules/@kilocode/cli/node_modules/@kilocode
resource: agentmemory://observation/obs_mujtp8op_727c23acf21c
tags: ["Kilocode CLI", "node_modules layout", "platform-specific binary", "commandrun"]
timestamp: 2026-09-27T12:57:04.054580+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 2
confidence: 1
---
# Summary

The command listed the local Kilocode CLI package contents and checked for JavaScript files under an onst path. It found only the cli-darwin-arm64 directory, indicating a platform-specific binary distribution rather than broad source files in that location.

## Facts
- Command targeted ~/.local/lib/node_modules/@kilocode/cli/node_modules/@kilocode.
- Only directory present was cli-darwin-arm64.
- No matching JavaScript files were returned by the find filter.
- Command exited with status 0.

## Concepts
- Kilocode CLI
- node_modules layout
- platform-specific binary

## Files
- `~/.local/lib/node_modules/@kilocode/cli/node_modules/@kilocode`

_Importance: 2 · Confidence: 1_
