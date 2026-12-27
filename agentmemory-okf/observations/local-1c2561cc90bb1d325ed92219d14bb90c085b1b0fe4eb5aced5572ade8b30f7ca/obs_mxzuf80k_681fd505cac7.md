---
type: CommandRun
title: himalaya message read fails with --id flag
description: terminal loop attempted to read 4 emails with incorrect CLI syntax
resource: agentmemory://observation/obs_mxzuf80k_681fd505cac7
tags: ["CLI argument parsing", "himalaya email client", "positional arguments vs flags", "commandrun"]
timestamp: 2026-12-23T08:00:42.068155+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 3
confidence: 1
---
# Summary

A shell loop tried to read four email messages via the himalaya CLI using --id, but himalaya message read requires the message ID as a positional argument after --account NAME. All four attempts returned the same argument error, though the surrounding shell command completed successfully with exit code 0.

## Facts
- Command: himalaya message read --account default --id followed by message ID, for IDs 370020, 370013, 370022, 370012
- Error: unexpected argument '--id' found; himalaya expects ID as positional argument after account name
- Correct usage: himalaya message read --account NAME ID
- himalaya binary at /opt/homebrew/bin/himalaya; shell exit code 0, tool status ok

## Concepts
- CLI argument parsing
- himalaya email client
- positional arguments vs flags

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
