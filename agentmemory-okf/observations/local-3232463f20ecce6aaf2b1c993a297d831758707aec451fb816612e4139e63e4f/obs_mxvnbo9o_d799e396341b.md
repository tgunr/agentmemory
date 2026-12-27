---
type: CommandRun
title: himalaya message read rejects --no-headers flag
description: Attempted to read emails 369740 and 369694 via terminal
resource: agentmemory://observation/obs_mxvnbo9o_d799e396341b
tags: ["himalaya email CLI", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-20T09:30:54.490543+00:00
source: agentmemory
session_id: local-3232463f20ecce6aaf2b1c993a297d831758707aec451fb816612e4139e63e4f
importance: 3
confidence: 1
---
# Summary

The user attempted to read two himalaya email messages using the --no-headers flag, but the himalaya message read subcommand does not accept that argument. Both message IDs (369740 and 369694) failed with the same argument error, showing the correct usage requires only --account and the message ID.

## Facts
- Command loop tried himalaya message read --account default --no-headers for IDs 369740 and 369694
- Both attempts returned: error: unexpected argument '--no-headers' found
- Correct usage per error: himalaya message read --account <NAME> <ID>
- Binary path: /opt/homebrew/bin/himalaya
- Exit code reported as 0 despite errors

## Concepts
- himalaya email CLI
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
