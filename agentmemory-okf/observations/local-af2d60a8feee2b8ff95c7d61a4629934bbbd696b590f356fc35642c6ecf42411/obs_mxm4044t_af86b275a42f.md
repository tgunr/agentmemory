---
type: CommandRun
title: Verified pnpm, node versions and Hermes tools inventory
description: Ran terminal command in apps/desktop to check tooling and list ~/.hermes/tools
resource: agentmemory://observation/obs_mxm4044t_af86b275a42f
tags: ["terminal command execution", "environment verification", "Hermes tools inventory", "commandrun"]
timestamp: 2026-12-13T17:20:06.893303+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to verify the availability and versions of pnpm and node, then list the contents of ~/.hermes/tools. The environment has Node v22.22.3 and multiple Hermes agent tools installed, confirming the desktop app development environment is properly configured.

## Facts
- pnpm located at /Users/davec/bin/pnpm
- node located at /Users/davec/.local/bin/node, version v22.22.3
- ~/.hermes/tools contains agent-browser-0.26.0-darwin-arm64, chromium-1208/1248/1254, cua-driver-0.21.0/0.28.2/0.52.0-darwin-arm64, facts.json, ffmpeg-9.0.1-darwin-arm64, just-1.59.0-darwin-arm64
- Command exit code 0, duration 936ms, cwd /Users/davec/.hermes/hermes-agent/apps/desktop

## Concepts
- terminal command execution
- environment verification
- Hermes tools inventory

## Files
- `~/.hermes/tools`

_Importance: 3 · Confidence: 1_
