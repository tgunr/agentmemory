---
type: CommandRun
title: pnpm install failed due to Node.js version mismatch
description: Attempted to install dependencies using pnpm
resource: agentmemory://observation/obs_mwwjdxd4_8480b4a5c437
tags: ["Node.js version mismatch", "pnpm engine requirement", "ERR_PNPM_UNSUPPORTED_ENGINE", "commandrun"]
timestamp: 2026-11-25T19:48:44.968651+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 6
confidence: 1
---
# Summary

The dependency installation failed because the environment's Node.js version (22.22.3) does not meet the project's requirement of version 26 or higher. This prevents the completion of the setup process.

## Facts
- Current Node.js version is 22.22.3
- Project requires Node.js version >=26 per ERR_PNPM_UNSUPPORTED_ENGINE
- node_modules directories do not exist in root or apps/desktop/

## Concepts
- Node.js version mismatch
- pnpm engine requirement
- ERR_PNPM_UNSUPPORTED_ENGINE

## Files
- `apps/desktop/node_modules`
- `node_modules`

_Importance: 6 · Confidence: 1_
