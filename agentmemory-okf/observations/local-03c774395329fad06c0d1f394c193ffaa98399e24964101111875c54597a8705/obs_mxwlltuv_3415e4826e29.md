---
type: CommandRun
title: himalaya message read failed due to unsupported --no-headers flag
description: Terminal command attempted to read email messages 369766 and 369767
resource: agentmemory://observation/obs_mxwlltuv_3415e4826e29
tags: ["himalaya CLI", "command-line argument validation", "commandrun"]
timestamp: 2026-12-21T01:30:35.239168+00:00
source: agentmemory
session_id: local-03c774395329fad06c0d1f394c193ffaa98399e24964101111875c54597a8705
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read himalaya email messages 369766 and 369767 using the --no-headers flag, which is not supported by the himalaya CLI. Both invocations returned an argument error indicating the correct syntax is `himalaya message read --account <NAME> <ID>`. The overall command exited 0 because the error output was absorbed by `head -60`.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default --no-headers for message IDs 369766 and 369767
- Error for both IDs: unexpected argument '--no-headers' found
- Correct usage shown: himalaya message read --account <NAME> <ID>
- Shell exit code was 0 because stderr was piped through head -60 (2>&1)
- Duration: 206 ms, tool name: terminal, status: ok

## Concepts
- himalaya CLI
- command-line argument validation

_Importance: 3 · Confidence: 1_
