---
type: CommandRun
title: Himalaya email search query parse error
description: Terminal command via himalaya CLI
resource: agentmemory://observation/obs_my23zxhf_72cfd402444e
tags: ["himalaya CLI", "email search query parsing", "command-line argument separation", "commandrun"]
timestamp: 2026-12-24T22:04:17.091892+00:00
source: agentmemory
session_id: local-4b83fb3f3616a061885f1be4e6161ad0db171490b6f012eb7906aa4f26b84c2a
importance: 3
confidence: 1
---
# Summary

A terminal command used himalaya envelope search to query emails by date, but himalaya rejected the query because `--page-size 100` was appended directly after the date filter without a separator. The shell process exited with code 0, so the CLI error appeared in stdout/stderr rather than as a process failure.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -- 'date 2026-12-24' --page-size 100 2&>1 | tail -60
- himalaya error: cannot parse search emails query `date 2026-12-24 --page-size 100`
- Parse error at query:1:17; expected space between filters, `and`, `or`, or end of input before `-`
- Terminal exit code was 0; command duration 939ms; is_error false

## Concepts
- himalaya CLI
- email search query parsing
- command-line argument separation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
