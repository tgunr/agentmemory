---
type: CommandRun
title: himalaya envelope list failed with unexpected argument error
description: Terminal command attempted Gmail envelope listing for 2026-12-25 and 2026-12-24
resource: agentmemory://observation/obs_my2un4w4_e76cf8dc5552
tags: ["CLI command error", "himalaya email client", "引数検証 / argument validation", "commandrun"]
timestamp: 2026-12-25T10:30:09.796411+00:00
source: agentmemory
session_id: local-965b1cacec3cd861135667010d4c25117802148291f563967792cd08273c4c32
importance: 3
confidence: 1
---
# Summary

A terminal command tried to list Gmail email envelopes using the himalaya CLI for dates 2026-12-25 and 2026-12-24, but failed because 'date' is not a valid positional argument for 'himalaya envelope list'. The command returned usage instructions instead of envelope data, indicating incorrect CLI syntax was used.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-25 and date 2026-12-24
- Error: unexpected argument 'date' found for both invocations
- CLI suggested: try '--help' for more information
- Exit code: 0 despite error message being printed
- Duration: 294ms, status: ok

## Concepts
- CLI command error
- himalaya email client
- 引数検証 / argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
