---
type: Error
title: Command failure: himalaya envelope list
description: Terminal command error with invalid argument
resource: agentmemory://observation/obs_mxoy77uj_e410e50186f0
tags: ["CLI argument error", "himalaya CLI", "error"]
timestamp: 2026-12-15T17:00:59.131367+00:00
source: agentmemory
session_id: local-28bb0776abd25da26cd03d390ee293ed37003f9c5ef6f50b3e5cba3a178b5757
importance: 3
confidence: 1
---
# Summary

The attempt to list unread envelopes using the 'himalaya' CLI failed because the '--unread' flag is not supported by the 'envelope list' subcommand. The tool output suggests checking '--help' for correct usage.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya envelope list --account default --unread --limit 50
- Error: unexpected argument '--unread' found
- Exit code: 2
- Valid usage pattern: himalaya envelope list --account <NAME>

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
