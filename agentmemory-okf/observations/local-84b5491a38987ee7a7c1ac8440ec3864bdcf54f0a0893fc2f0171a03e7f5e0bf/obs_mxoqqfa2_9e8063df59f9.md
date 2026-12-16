---
type: Error
title: Terminal command failed: himalaya envelope list
description: Invalid argument usage for himalaya CLI
resource: agentmemory://observation/obs_mxoqqfa2_9e8063df59f9
tags: ["CLI argument error", "himalaya CLI", "error"]
timestamp: 2026-12-15T13:31:58.298579+00:00
source: agentmemory
session_id: local-84b5491a38987ee7a7c1ac8440ec3864bdcf54f0a0893fc2f0171a03e7f5e0bf
importance: 3
confidence: 1
---
# Summary

The attempt to list himalaya envelopes for a specific date range failed because 'date' is not a valid argument for the 'envelope list' command. The CLI expects different options according to the usage instructions.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-14..2026-12-15
- Error: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
