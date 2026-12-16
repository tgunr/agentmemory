---
type: Error
title: Himalaya CLI command failure
description: Attempted to list envelopes with invalid 'date' argument
resource: agentmemory://observation/obs_mxp1f4e4_28aef3167a68
tags: ["CLI argument error", "himalaya CLI", "error"]
timestamp: 2026-12-15T18:31:06.748806+00:00
source: agentmemory
session_id: local-eb68aa9046af4c36029cbe4f36b403a28f10de83580417e40b554850a8171b1b
importance: 3
confidence: 1
---
# Summary

The attempt to use the 'date' argument with the 'himalaya envelope list' command failed because the CLI does not recognize 'date' as a valid argument. The command syntax for filtering by date needs to be corrected based on the tool's help documentation.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-15
- Error: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
