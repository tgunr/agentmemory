---
type: Error
title: Command Failure: himalaya envelope list
description: Attempted to use unsupported --limit flag with himalaya CLI
resource: agentmemory://observation/obs_mxp2hojj_203b94b3faaa
tags: ["CLI argument error", "himalaya CLI", "command syntax", "error"]
timestamp: 2026-12-15T19:01:05.791631+00:00
source: agentmemory
session_id: local-e0252139d301a32fe77e1c5bf4c1ff1f736101c102680ea1f1c7ba00924cbaf6
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes with a limit parameter failed because the 'himalaya' CLI tool does not support the '--limit' argument for the 'envelope list' command. The command must be restructured to follow the correct usage pattern.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --limit 20
- Error: unexpected argument '--limit' found
- Correct usage: himalaya envelope list --account <NAME>
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI
- command syntax

_Importance: 3 · Confidence: 1_
