---
type: Error
title: Command failure: himalaya envelope list
description: Attempted to use an invalid 'date' argument in terminal
resource: agentmemory://observation/obs_mxop1pug_37b80c85d82c
tags: ["CLI argument error", "himalaya CLI", "error"]
timestamp: 2026-12-15T12:44:45.976178+00:00
source: agentmemory
session_id: local-e46bedce477bbf6a37593543ed851b2850ace0d94fd6e12858f5564ae44213d5
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes for a specific date via the 'himalaya' CLI failed because the 'date' argument is not supported by the 'envelope list' command. The tool output suggests checking '--help' for correct usage.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-15
- Error: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
