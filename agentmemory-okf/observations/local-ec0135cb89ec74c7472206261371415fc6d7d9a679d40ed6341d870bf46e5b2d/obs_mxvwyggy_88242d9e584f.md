---
type: CommandRun
title: Himalaya envelope list rejects unsupported after argument
description: Terminal command execution failed with exit code 2
resource: agentmemory://observation/obs_mxvwyggy_88242d9e584f
tags: ["CLI command argument validation", "Himalaya email client", "command line interface", "commandrun"]
timestamp: 2026-12-20T14:00:34.016694+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 3
confidence: 1
---
# Summary

The user tried to filter Himalaya email envelopes by date using a positional 'after' argument, but the CLI does not support it. The command failed immediately, indicating that date filtering must be done through supported options instead. The user should check 'himalaya envelope list --help' for the correct syntax.

## Facts
- Executed command: himalaya envelope list -a gmail -s 30 after 2026-12-17
- Error message: unexpected argument 'after' found
- Exit code: 2
- Valid usage: himalaya envelope list [OPTIONS], help available via --help

## Concepts
- CLI command argument validation
- Himalaya email client
- command line interface

_Importance: 3 · Confidence: 1_
