---
type: CommandRun
title: Himalaya envelope list command failed
description: Attempting to list envelopes with filters
resource: agentmemory://observation/obs_mwurigpj_4ee392c172b0
tags: ["CLI query DSL", "himalaya mail client", "envelope management", "commandrun"]
timestamp: 2026-11-24T14:00:41.239115+00:00
source: agentmemory
session_id: local-09d27c47d57cd6f403f5442e37959dad290f64bb3b42858ec91279078e371731
importance: 3
confidence: 1
---
# Summary

The user attempted to list mail envelopes from the 'default' account filtered by date and the absence of a 'seen' flag. The command failed with an error, and the output provided was the help text for the Himalaya CLI, suggesting a syntax error in the query DSL or command arguments.

## Facts
- Command attempted: `himalaya envelope list --help; himalaya envelope list --account default --page-size 20 -- after 2026-11-22 and not flag seen`
- The command failed with exit code 2
- The tool output contains the help documentation for `himalaya envelope list`

## Concepts
- CLI query DSL
- himalaya mail client
- envelope management

## Files
- `None`

_Importance: 3 · Confidence: 1_
