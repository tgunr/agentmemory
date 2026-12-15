---
type: Error
title: Terminal command failed: Directory not found
description: Attempted to run vitest in apps/desktop
resource: agentmemory://observation/obs_mwwjo44j_53bc4775d2ab
tags: ["vitest", "directory traversal error", "pnpm", "error"]
timestamp: 2026-11-25T19:56:40.291225+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

The agent attempted to run a specific Vitest test suite by changing directory into apps/desktop. However, the directory does not exist at the expected path, causing the shell command to fail.

## Facts
- Command failed with exit code 1
- Error message: "cd: apps/desktop: No such file or directory"
- Target test: src/app/shell/statusbar-visibility.test.tsx
- Node version used: 26.12.1

## Concepts
- vitest
- directory traversal error
- pnpm

_Importance: 4 · Confidence: 1_
