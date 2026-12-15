---
type: FileRead
title: Inspect update_cmd.py implementation
description: Examining the hermes-agent update mechanism
resource: agentmemory://observation/obs_mt5hxjkr_2b2ccaa0f45c
tags: ["zip-slip protection", "atomic file replacement", "path traversal prevention", "symlink security", "fileread"]
timestamp: 2026-08-23T07:39:07.223545+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 5
confidence: 1
---
# Summary

The user read a segment of the update command logic in hermes_cli. The code implements a robust update process that uses staging and atomic renames to prevent a broken installation state during interruptions.

## Facts
- The update process downloads a GitHub source ZIP for the specified branch.
- Includes security checks against zip-slip (path traversal) attacks.
- Explicitly rejects ZIP members that are symlinks to prevent arbitrary file planting.
- Uses a two-phase replacement strategy (Issue #76104) to ensure atomicity.
- Preserves specific directories: venv, node_modules, .git, and .env.
- Calculates required disk space before proceeding with the update.

## Concepts
- zip-slip protection
- atomic file replacement
- path traversal prevention
- symlink security

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py`

_Importance: 5 · Confidence: 1_
