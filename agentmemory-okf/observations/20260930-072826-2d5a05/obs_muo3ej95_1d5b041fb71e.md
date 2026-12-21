---
type: CommandRun
title: Missing vitest and @hermes/shared in desktop app node_modules
description: Verified dependencies in ~/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_muo3ej95_1d5b041fb71e
tags: ["node_modules dependency check", "vitest", "@hermes/shared", "monorepo workspace", "commandrun"]
timestamp: 2026-09-30T12:39:45.395328+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 3
confidence: 1
---
# Summary

A terminal command checked for the vitest binary and the @hermes/shared package in the Hermes desktop app's node_modules. Neither dependency is present, suggesting an incomplete or missing installation in this workspace.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop
- node_modules/.bin/vitest does not exist
- node_modules/@hermes/shared does not exist
- Both ls commands returned "No such file or directory" with exit_code 0

## Concepts
- node_modules dependency check
- vitest
- @hermes/shared
- monorepo workspace

## Files
- `~/.hermes/hermes-agent/apps/desktop`

_Importance: 3 · Confidence: 1_
