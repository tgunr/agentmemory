---
type: Error
title: Terminal command failed: himalaya envelope list
description: Attempted to list gmail envelopes with an invalid 'date' argument
resource: agentmemory://observation/obs_mxp1f4o4_b37aee0e9237
tags: ["CLI argument error", "himalaya CLI", "error"]
timestamp: 2026-12-15T18:31:07.108754+00:00
source: agentmemory
session_id: local-eb68aa9046af4c36029cbe4f36b403a28f10de83580417e40b554850a8171b1b
importance: 3
confidence: 1
---
# Summary

The attempt to filter himalaya envelope list by date using a positional 'date' argument failed because the CLI does not recognize it. The user needs to check '--help' to find the correct syntax for date filtering.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-15
- Exit code: 2
- Error message: unexpected argument 'date' found

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
