---
type: CommandRun
title: himalaya message read fails with unsupported --no-headers flag
description: Terminal command attempted to read Gmail messages 115053 and 115081
resource: agentmemory://observation/obs_my3zdz9h_ec44fec4a403
tags: ["himalaya email CLI", "command line argument validation", "commandrun"]
timestamp: 2026-12-26T05:30:46.853928+00:00
source: agentmemory
session_id: local-d1f7a61885c2ec4443dcf059058c363690e801862ae20f3a988feee95cb7bb28
importance: 4
confidence: 1
---
# Summary

A terminal command tried to read two Gmail messages using the himalaya email CLI, but the --no-headers flag is not supported by himalaya message read. Both invocations failed with an argument error, though the overall tool call reported success with exit code 0. One of the messages (115081) was noted as relating to an Apple account reset.

## Facts
- Command used /opt/homebrew/bin/himalaya message read with --account gmail --no-headers for message IDs 115053 and 115081
- Both attempts returned error: unexpected argument '--no-headers' found
- Correct usage per error: himalaya message read --account <NAME> <ID>
- Message 115081 was labeled as related to an Apple reset
- Tool-level status was ok with exit_code 0 despite CLI errors

## Concepts
- himalaya email CLI
- command line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
