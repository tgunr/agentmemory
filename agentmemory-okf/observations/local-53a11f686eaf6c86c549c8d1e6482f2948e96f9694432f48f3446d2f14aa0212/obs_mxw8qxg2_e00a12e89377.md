---
type: CommandRun
title: himalaya message read failed due to invalid --no-headers flag
description: Terminal command attempted to read two email messages but himalaya rejected --no-headers
resource: agentmemory://observation/obs_mxw8qxg2_e00a12e89377
tags: ["himalaya email client", "CLI flag validation", "commandrun"]
timestamp: 2026-12-20T19:30:38.162658+00:00
source: agentmemory
session_id: local-53a11f686eaf6c86c549c8d1e6482f2948e96f9694432f48f3446d2f14aa0212
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read email messages 114801 (gmail account) and 369766 (default account) using himalaya with the --no-headers flag. The himalaya CLI rejected --no-headers as an unexpected argument for both message reads, printing usage information instead of message content. The overall shell command completed with exit code 0 despite the per-message errors.

## Facts
- Command ran via terminal tool with duration 179ms, status ok, exit_code 0
- Message ID 114801 was read with account gmail; message ID 369766 with account default
- Binary used: /opt/homebrew/bin/himalaya
- Both himalaya calls failed: "unexpected argument '--no-headers' found" because that flag is not supported by `himalaya message read`
- Tip from himalaya: pass '--no-headers' as a value using '-- --no-headers'

## Concepts
- himalaya email client
- CLI flag validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
