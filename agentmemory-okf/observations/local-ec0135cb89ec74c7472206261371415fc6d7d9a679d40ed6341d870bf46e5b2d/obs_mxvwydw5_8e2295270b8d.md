---
type: CommandRun
title: Failed himalaya CLI command due to invalid -o flag
description: Terminal command returned exit code 2
resource: agentmemory://observation/obs_mxvwydw5_8e2295270b8d
tags: ["CLI argument parsing", "himalaya email client", "command line interface", "commandrun"]
timestamp: 2026-12-20T14:00:30.675919+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 4
confidence: 1
---
# Summary

The terminal attempted to run a himalaya command to list envelopes after 2026-12-17 with JSON output, but failed because the -o flag is not recognized by the himalaya CLI. The command returned exit code 2 with a usage message, indicating invalid argument syntax rather than a runtime or network error.

## Facts
- Command executed: himalaya -o json envelope list -a default -s 30 after 2026-12-17
- Error message: unexpected argument '-o' found
- Exit code: 2
- himalaya binary does not accept -o as a global option

## Concepts
- CLI argument parsing
- himalaya email client
- command line interface

_Importance: 4 · Confidence: 1_
