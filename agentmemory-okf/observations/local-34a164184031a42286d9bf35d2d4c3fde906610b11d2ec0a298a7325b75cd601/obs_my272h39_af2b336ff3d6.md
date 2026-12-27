---
type: CommandRun
title: himalaya envelope list fails with unexpected 'date' argument
description: CLI email client used with invalid date filter for default and gmail accounts
resource: agentmemory://observation/obs_my272h39_af2b336ff3d6
tags: ["himalaya CLI email client", "command line argument validation", "commandrun"]
timestamp: 2026-12-24T23:30:14.661110+00:00
source: agentmemory
session_id: local-34a164184031a42286d9bf35d2d4c3fde906610b11d2ec0a298a7325b75cd601
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes for the default and gmail accounts on 2026-12-23 using the himalaya CLI. The date positional argument is not supported by himalaya envelope list, causing both invocations to fail with an unexpected argument error and print the usage help.

## Facts
- Command ran: himalaya envelope list --account default date 2026-12-23 and --account gmail date 2026-12-23
- Both accounts returned: error: unexpected argument 'date' found
- himalaya binary located at /opt/homebrew/bin/himalaya
- Target date was 2026-12-23; exit code was 0 despite error output

## Concepts
- himalaya CLI email client
- command line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
