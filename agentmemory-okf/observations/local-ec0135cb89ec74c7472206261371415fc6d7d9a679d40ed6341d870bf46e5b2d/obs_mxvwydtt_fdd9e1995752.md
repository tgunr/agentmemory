---
type: CommandRun
title: Himalaya CLI envelope list command failed with invalid flag
description: Attempted to list Gmail envelopes after 2026-12-17 with -o json flag
resource: agentmemory://observation/obs_mxvwydtt_fdd9e1995752
tags: ["CLI argument parsing", "Himalaya email client", "command line error handling", "commandrun"]
timestamp: 2026-12-20T14:00:30.591508+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 3
confidence: 1
---
# Summary

The user tried to list Gmail email envelopes using the Himalaya CLI with JSON output formatting, but the command failed because the -o flag is not accepted in that position. The error indicates Himalaya's argument parser does not support -o json as a global option before the subcommand. No envelopes were retrieved.

## Facts
- Command executed: himalaya -o json envelope list -a gmail -s 30 after 2026-12-17
- Error message: error: unexpected argument '-o' found
- Expected usage: himalaya [OPTIONS] [COMMAND]
- Exit code: 2
- Account specified: gmail
- Size limit: 30 envelopes
- Date filter: after 2026-12-17

## Concepts
- CLI argument parsing
- Himalaya email client
- command line error handling

_Importance: 3 · Confidence: 1_
