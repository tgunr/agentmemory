---
type: Error
title: Command failure: himalaya envelope list
description: Incorrect argument usage for himalaya CLI
resource: agentmemory://observation/obs_mxoqqflg_71f21c8b3251
tags: ["CLI argument error", "himalaya CLI", "command line interface", "error"]
timestamp: 2026-12-15T13:31:58.708679+00:00
source: agentmemory
session_id: local-84b5491a38987ee7a7c1ac8440ec3864bdcf54f0a0893fc2f0171a03e7f5e0bf
importance: 3
confidence: 1
---
# Summary

The attempt to list gmail envelopes within a specific date range failed because the 'date' argument is not recognized by the himalaya envelope list command. The CLI expects specific options rather than a positional 'date' argument.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-14..2026-12-15
- Error message: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI
- command line interface

_Importance: 3 · Confidence: 1_
