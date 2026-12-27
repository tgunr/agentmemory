---
type: CommandRun
title: Inspect desktop app build scripts in package.json
description: Grepped desktop package.json for build and dist script definitions
resource: agentmemory://observation/obs_mv2qadny_cfee38202220
tags: ["npm scripts", "build pipeline", "macOS distribution", "package.json", "commandrun"]
timestamp: 2026-10-10T18:29:09.163463+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

The agent inspected the desktop app's package.json to understand how builds and macOS distribution are configured. It found that building uses node scripts/build.mjs, while both dist and dist:mac run the build followed by npm run builder, with the mac target passing a --mac flag.

## Facts
- package.json line 30: "build": "node scripts/build.mjs"
- package.json line 35: "dist": "npm run build && npm run builder"
- package.json line 38: "dist:mac": "npm run build && npm run builder -- --mac"
- Command exited with code 0 and no errors

## Concepts
- npm scripts
- build pipeline
- macOS distribution
- package.json

## Files
- `~/.hermes/hermes-agent/apps/desktop/package.json`

_Importance: 3 · Confidence: 1_
