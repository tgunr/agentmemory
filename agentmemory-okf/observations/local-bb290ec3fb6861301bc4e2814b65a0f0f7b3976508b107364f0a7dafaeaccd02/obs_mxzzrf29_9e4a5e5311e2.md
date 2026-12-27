---
type: CommandRun
title: Himalaya version check via terminal
description: Executed /opt/homebrew/bin/himalaya --version; date
resource: agentmemory://observation/obs_mxzzrf29_9e4a5e5311e2
tags: ["terminal command execution", "email client", "version verification", "macOS", "commandrun"]
timestamp: 2026-12-23T10:30:09.153397+00:00
source: agentmemory
session_id: local-bb290ec3fb6861301bc4e2814b65a0f0f7b3976508b107364f0a7dafaeaccd02
importance: 3
confidence: 1
---
# Summary

The terminal tool ran a version check for the himalaya email client and printed the system date. The command completed successfully in 800ms, confirming himalaya v2.1.0 with multiple protocol and backend features enabled on macOS aarch64.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya --version; date
- Status: ok, exit code: 0, duration: 800 ms
- Himalaya version: v2.1.0 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- System date: Wed Dec 23 04:30:09 CST 2026

## Concepts
- terminal command execution
- email client
- version verification
- macOS

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
