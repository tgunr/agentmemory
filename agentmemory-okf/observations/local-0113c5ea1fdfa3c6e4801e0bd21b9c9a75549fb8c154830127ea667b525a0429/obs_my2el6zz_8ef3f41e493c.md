---
type: CommandRun
title: himalaya folder list command failed
description: Attempted to list email folders for default and gmail accounts via terminal
resource: agentmemory://observation/obs_my2el6zz_8ef3f41e493c
tags: ["himalaya CLI", "email folder listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T03:00:45.359991+00:00
source: agentmemory
session_id: local-0113c5ea1fdfa3c6e4801e0bd21b9c9a75549fb8c154830127ea667b525a0429
importance: 3
confidence: 1
---
# Summary

The agent tried to list mail folders using the himalaya email CLI for two accounts, but the invocation failed because 'folder' is not a recognized subcommand. The terminal tool reported success (exit_code 0) despite the error output, likely due to pipe exit code masking. No folders were retrieved.

## Facts
- Executed: /opt/homebrew/bin/himalaya folder list --account default and --account gmail
- Both commands returned: error: unrecognized subcommand 'folder'
- Tool wrapper reported exit_code 0, status ok, error null, duration 243ms
- himalaya CLI at /opt/homebrew/bin/himalaya does not support a 'folder' subcommand

## Concepts
- himalaya CLI
- email folder listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
