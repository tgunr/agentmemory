---
type: CommandRun
title: Himalaya CLI command failed
description: Attempting to list envelopes via himalaya CLI
resource: agentmemory://observation/obs_mwrwmd92_181959e50ae6
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-11-22T14:00:22.931756+00:00
source: agentmemory
session_id: local-8b66bf3ef9e78198fdb9c6455b83ca7f764d20473085d2cd22c03091e7c1c7b9
importance: 3
confidence: 1
---
# Summary

The attempt to fetch envelope data using the himalaya CLI failed because the '-o' flag is not recognized by the tool. The command syntax needs to be corrected based on the tool's help documentation.

## Facts
- Command used: himalaya -o json envelope list --account default --page-size 40 'after 2026-11-19 and not flag seen'
- Error: unexpected argument '-o' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
