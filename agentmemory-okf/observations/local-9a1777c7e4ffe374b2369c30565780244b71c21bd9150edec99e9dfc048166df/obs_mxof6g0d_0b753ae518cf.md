---
type: CommandRun
title: List Himalaya envelopes via terminal
description: Attempted to fetch account envelope list using himalaya CLI
resource: agentmemory://observation/obs_mxof6g0d_0b753ae518cf
tags: ["CLI timeout", "himalaya CLI", "envelope list", "commandrun"]
timestamp: 2026-12-15T08:08:30.349111+00:00
source: agentmemory
session_id: local-9a1777c7e4ffe374b2369c30565780244b71c21bd9150edec99e9dfc048166df
importance: 3
confidence: 1
---
# Summary

An attempt was made to list envelopes for the default account using the himalaya CLI. The process timed out after 25 seconds, resulting in no data being captured in the temporary JSON files.

## Facts
- Command: himalaya envelope list --account default --page-size 10 --json
- The command failed with exit code 124, indicating a timeout occurred.
- The timeout was set to 25 seconds via the 'timeout' bash command.
- Output files /tmp/him-default.json and /tmp/him-default.err were empty (0 bytes).

## Concepts
- CLI timeout
- himalaya CLI
- envelope list

## Files
- `/tmp/him-default.json`
- `/tmp/him-default.err`

_Importance: 3 · Confidence: 1_
