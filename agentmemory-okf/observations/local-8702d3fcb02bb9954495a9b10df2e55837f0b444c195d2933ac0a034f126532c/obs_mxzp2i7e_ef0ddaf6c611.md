---
type: CommandRun
title: Himalaya email read command failed due to unsupported --preview flag
description: Loop over message IDs 369927-370013 attempting himalaya message read with --preview
resource: agentmemory://observation/obs_mxzp2i7e_ef0ddaf6c611
tags: ["himalaya CLI", "command line argument error", "email message reading", "commandrun"]
timestamp: 2026-12-23T05:30:50.666334+00:00
source: agentmemory
session_id: local-8702d3fcb02bb9954495a9b10df2e55837f0b444c195d2933ac0a034f126532c
importance: 4
confidence: 1
---
# Summary

A shell loop attempted to read five email messages via the himalaya CLI using the --preview flag, but that flag is not supported by himalaya message read. Every invocation returned the same argument error, so no message content was retrieved. The command itself completed without a shell error, but the intended email reading did not succeed.

## Facts
- Command ran for message IDs: 369927, 369928, 369931, 369972, 370013
- Binary used: /opt/homebrew/bin/himalaya message read --account default <ID> --preview --no-headers
- All 5 invocations failed with: error: unexpected argument '--preview' found
- Correct usage per error: himalaya message read --account <NAME> <ID>
- Tool status: ok, exit_code: 0, duration_ms: 280, is_error: false

## Concepts
- himalaya CLI
- command line argument error
- email message reading

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
