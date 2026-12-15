---
type: Error
title: Terminal Command Failure: himalaya envelope list
description: Attempted to use invalid 'after' argument with himalaya CLI
resource: agentmemory://observation/obs_mx3c56gz_194f7148dd0e
tags: ["CLI argument error", "himalaya CLI", "envelope listing", "error"]
timestamp: 2026-11-30T14:00:22.787989+00:00
source: agentmemory
session_id: local-c14787bcb7fb73bf86111f675c9a0b155fe83c678631300fda8215ca3a231b33
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes using a date filter via the 'after' positional argument failed because the 'himalaya' CLI does not recognize that argument. This indicates the syntax for filtering envelopes by date is incorrect or uses a different flag.

## Facts
- Command attempted: himalaya envelope list --account default --page-size 25 after 2026-11-28
- Error message: unexpected argument 'after' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI
- envelope listing

_Importance: 3 · Confidence: 1_
