---
type: CommandRun
title: himalaya message read fails due to --id flag misuse
description: Attempted to read 3 Gmail messages via terminal
resource: agentmemory://observation/obs_mxzuf88e_0e7ba196ba83
tags: ["himalaya CLI", "command-line argument parsing", "positional arguments vs flags", "commandrun"]
timestamp: 2026-12-23T08:00:42.350344+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 3
confidence: 1
---
# Summary

A shell loop tried to read three Gmail messages (IDs 114935, 114926, 114924) via the himalaya CLI using the --id flag, but himalaya expects the message ID as a positional argument after --account <NAME>. All three reads failed identically, indicating a syntax error in the command rather than a missing message or account issue.

## Facts
- Command loop targeted message IDs 114935, 114926, and 114924 using /opt/homebrew/bin/himalaya
- All three attempts failed with "error: unexpected argument '--id' found"
- Correct himalaya usage is: himalaya message read --account <NAME> <ID> with ID as positional argument
- Tool: terminal, exit code 0, status ok, duration 232ms

## Concepts
- himalaya CLI
- command-line argument parsing
- positional arguments vs flags

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
