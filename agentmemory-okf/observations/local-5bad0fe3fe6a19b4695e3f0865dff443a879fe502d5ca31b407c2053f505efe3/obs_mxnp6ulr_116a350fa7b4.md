---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list envelopes with date filtering
resource: agentmemory://observation/obs_mxnp6ulr_116a350fa7b4
tags: ["CLI argument error", "himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-12-14T20:00:59.247844+00:00
source: agentmemory
session_id: local-5bad0fe3fe6a19b4695e3f0865dff443a879fe502d5ca31b407c2053f505efe3
importance: 3
confidence: 1
---
# Summary

The user attempted to list envelopes using a date filter 'after', but the himalaya CLI rejected this as an invalid argument. This indicates the command syntax for filtering envelopes needs to be corrected or discovered via --help.

## Facts
- Command used: himalaya envelope list --account default after 2026-12-11 limit 60
- Command failed with error: unexpected argument 'after' found
- The 'himalaya' CLI does not support the 'after' argument for the 'envelope list' command

## Concepts
- CLI argument error
- himalaya CLI
- envelope management

_Importance: 3 · Confidence: 1_
