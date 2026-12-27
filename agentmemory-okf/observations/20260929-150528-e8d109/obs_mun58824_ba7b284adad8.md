---
type: CommandRun
title: tsc not found in local node_modules
description: Checked for local TypeScript compiler in desktop app
resource: agentmemory://observation/obs_mun58824_ba7b284adad8
tags: ["TypeScript compiler", "node_modules bin", "commandrun"]
timestamp: 2026-09-29T20:43:04.009919+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

Checked whether a local TypeScript compiler binary exists in the desktop app's node_modules. It does not, so TypeScript compilation would need a global install or alternative tooling.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop
- node_modules/.bin/tsc does not exist locally
- Exit code 0 (fallback echo executed)

## Concepts
- TypeScript compiler
- node_modules bin

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 2 · Confidence: 1_
