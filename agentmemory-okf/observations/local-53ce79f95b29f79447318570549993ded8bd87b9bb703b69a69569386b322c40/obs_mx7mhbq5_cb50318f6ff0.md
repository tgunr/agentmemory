---
type: CommandRun
title: Himalaya envelope list fails with unexpected argument error
description: Terminal command returned exit code 2 due to invalid 'after' argument
resource: agentmemory://observation/obs_mx7mhbq5_cb50318f6ff0
tags: ["CLI argument parsing", "himalaya email client", "command-line error handling", "commandrun"]
timestamp: 2026-12-03T14:00:50.333987+00:00
source: agentmemory
session_id: local-53ce79f95b29f79447318570549993ded8bd87b9bb703b69a69569386b322c40
importance: 4
confidence: 1
---
# Summary

A terminal command using himalaya to list envelopes failed because the 'after' argument is not supported by the 'himalaya envelope list' subcommand. The CLI returned usage information indicating the argument was unexpected. This suggests the date-filtering syntax used is invalid for this version or subcommand of himalaya.

## Facts
- Command executed: himalaya envelope list --account default -s 30 after 2026-12-01
- Error message: error: unexpected argument 'after' found
- Exit code: 2, status: error, is_error: true
- Task ID: cron:a9b330e497a5:5c158f71fbaf4ce6a73f344b45c02319
- Tool call ID: call_81690fe922694cfcbc8978002cc567e7

## Concepts
- CLI argument parsing
- himalaya email client
- command-line error handling

_Importance: 4 · Confidence: 1_
