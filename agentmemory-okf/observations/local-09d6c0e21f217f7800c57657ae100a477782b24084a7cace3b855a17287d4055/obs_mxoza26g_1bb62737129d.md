---
type: Error
title: Himalaya CLI Command Failure
description: Attempted to list envelopes with an invalid 'date' argument
resource: agentmemory://observation/obs_mxoza26g_1bb62737129d
tags: ["CLI syntax error", "himalaya CLI", "command line arguments", "error"]
timestamp: 2026-12-15T17:31:11.368271+00:00
source: agentmemory
session_id: local-09d6c0e21f217f7800c57657ae100a477782b24084a7cace3b855a17287d4055
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes using the himalaya CLI failed because the 'date' argument is not supported by the 'envelope list' command. The user needs to check the correct CLI syntax or use --help to find valid options.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-15
- Error: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI syntax error
- himalaya CLI
- command line arguments

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
