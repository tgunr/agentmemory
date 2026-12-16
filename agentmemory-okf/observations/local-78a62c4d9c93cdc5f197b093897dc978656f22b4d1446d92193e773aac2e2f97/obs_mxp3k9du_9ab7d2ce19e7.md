---
type: Error
title: Command failure: himalaya envelope list
description: Attempted to list envelopes with invalid 'date' argument
resource: agentmemory://observation/obs_mxp3k9du_9ab7d2ce19e7
tags: ["CLI argument error", "himalaya CLI", "command syntax", "error"]
timestamp: 2026-12-15T19:31:05.730319+00:00
source: agentmemory
session_id: local-78a62c4d9c93cdc5f197b093897dc978656f22b4d1446d92193e773aac2e2f97
importance: 3
confidence: 1
---
# Summary

The user attempted to use the 'himalaya' CLI to list envelopes for a specific date, but the command syntax was incorrect. The 'date' argument is not supported by the 'envelope list' subcommand in its current form.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-15
- Error: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI
- command syntax

_Importance: 3 · Confidence: 1_
