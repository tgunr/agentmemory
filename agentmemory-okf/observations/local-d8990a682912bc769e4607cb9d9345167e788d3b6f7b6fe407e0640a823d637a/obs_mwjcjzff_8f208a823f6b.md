---
type: FileRead
title: Read contributing guide documentation
description: Inspecting development and environment setup instructions
resource: agentmemory://observation/obs_mwjcjzff_8f208a823f6b
tags: ["Python environment isolation", "HERMES_PYTHON", "pnpm workspace management", "dependency consistency", "development environment setup", "fileread"]
timestamp: 2026-11-16T14:16:29.974888+00:00
source: agentmemory
session_id: local-d8990a682912bc769e4607cb9d9345167e788d3b6f7b6fe407e0640a823d637a
importance: 3
confidence: 1
---
# Summary

The user inspected the developer guide to understand environment isolation and dependency management. This reveals specific requirements for setting up Python environments via HERMES_PYTHON and managing JavaScript workspaces using pnpm.

## Facts
- PM builds from committed locks and checks dependency consistency.
- To keep test environments outside the checkout, use an absolute path and set HERMES_PYTHON.
- The canonical runner clears PYTHONPATH; pytest must be in the interpreter's own environment.
- JS workspaces require pnpm via `just js-install` or `pnpm install --frozen-lockfile`.
- A root `preinstall` script enforces a specific pnpm version pinned in `pm/lock.json`.

## Concepts
- Python environment isolation
- HERMES_PYTHON
- pnpm workspace management
- dependency consistency
- development environment setup

## Files
- `~/.hermes/hermes-agent/website/docs/developer-guide/contributing.md`

_Importance: 3 · Confidence: 1_
