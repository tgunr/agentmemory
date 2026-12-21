---
type: CommandRun
title: Inspected vitest and assistant-ui dependencies
description: Ran a terminal check in the hermes-agent repo for test tooling and desktop dependencies
resource: agentmemory://observation/obs_muo3f7bf_0af4c2831f14
tags: ["vitest", "Node.js monorepo", "@hermes workspace packages", "assistant-ui dependencies", "package.json", "commandrun"]
timestamp: 2026-09-30T12:40:16.585195+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 3
confidence: 1
---
# Summary

The terminal command verified local test tooling and installed @hermes workspace packages in the agent repository. It also surfaced the first assistant-ui dependency versions in the desktop app manifest. This confirms available test runner and package layout for further work.

## Facts
- Command executed in ~/.hermes/hermes-agent and exited with code 0.
- node_modules/.bin/vitest exists.
- node_modules/@hermes/ink and node_modules/@hermes/shared exist.
- apps/desktop/package.json lists @assistant-ui/core 0.2.23, @assistant-ui/react 0.14.24, and @assistant-ui/react-streamdown 0.3.5 as dependencies.

## Concepts
- vitest
- Node.js monorepo
- @hermes workspace packages
- assistant-ui dependencies
- package.json

## Files
- `~/.hermes/hermes-agent/apps/desktop/package.json`
- `~/.hermes/hermes-agent/node_modules/.bin/vitest`

_Importance: 3 · Confidence: 1_
