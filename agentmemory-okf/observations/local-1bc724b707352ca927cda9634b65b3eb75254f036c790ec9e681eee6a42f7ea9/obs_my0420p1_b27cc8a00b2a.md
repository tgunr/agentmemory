---
type: CommandRun
title: himalaya message read fails with unsupported --no-headers flag
description: Attempted to read Gmail messages 114935 and 114947 via himalaya CLI
resource: agentmemory://observation/obs_my0420p1_b27cc8a00b2a
tags: ["himalaya CLI", "email client command-line", "command-line argument error", "commandrun"]
timestamp: 2026-12-23T12:30:22.213183+00:00
source: agentmemory
session_id: local-1bc724b707352ca927cda9634b65b3eb75254f036c790ec9e681eee6a42f7ea9
importance: 4
confidence: 1
---
# Summary

A terminal loop attempted to read two Gmail messages (114935, 114947) using the himalaya CLI with --no-headers, but that flag is unsupported by `himalaya message read`. Both invocations returned an argument error, though the overall shell command exited 0 because stderr was piped through head.

## Facts
- Command ran at 2026-12-23T12:30:22.213183+00:00 using /opt/homebrew/bin/himalaya
- Targeted Gmail account messages 114935 and 114947 with --no-headers flag
- Both reads failed: error: unexpected argument '--no-headers' found
- himalaya message read usage does not accept --no-headers
- Shell exit code was 0 despite himalaya errors (output piped through head)

## Concepts
- himalaya CLI
- email client command-line
- command-line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
