---
type: CommandRun
title: Himalaya message read fails with unsupported --no-headers flag
description: Terminal command attempted to read email message ID 369827
resource: agentmemory://observation/obs_mxx0lpuk_491a23f70a66
tags: ["Himalaya CLI", "email client command line", "command line argument validation", "commandrun"]
timestamp: 2026-12-21T08:30:24.284437+00:00
source: agentmemory
session_id: local-f361765de6802b96c2953d5e32e77d45d873e9fa5a830473564021ff1270204b
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read a Himalaya email message (ID 369827) using the --no-headers flag, which is not a valid argument for `himalaya message read`. The command returned an error about the unexpected argument but exited with code 0, indicating a potential mismatch between error reporting and process exit status.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369827 --no-headers 2>&1 | head -60
- Error: unexpected argument '--no-headers' found
- Exit code: 0 despite error output
- Duration: 199ms
- Task ID: cron:4146a8cc1cca:07a9f72a6efd4d5392da204853db4331
- Tool: terminal

## Concepts
- Himalaya CLI
- email client command line
- command line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
