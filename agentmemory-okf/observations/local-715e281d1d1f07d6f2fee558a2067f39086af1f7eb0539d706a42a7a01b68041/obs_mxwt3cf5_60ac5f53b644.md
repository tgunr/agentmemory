---
type: CommandRun
title: Himalaya email client version check
description: Terminal command executed to verify himalaya version and system date
resource: agentmemory://observation/obs_mxwt3cf5_60ac5f53b644
tags: ["email client", "himalaya", "CLI tool", "version check", "commandrun"]
timestamp: 2026-12-21T05:00:09.761772+00:00
source: agentmemory
session_id: local-715e281d1d1f07d6f2fee558a2067f39086af1f7eb0539d706a42a7a01b68041
importance: 2
confidence: 1
---
# Summary

A terminal command checked the version of the himalaya email client and printed the system date. Himalaya v2.1.0 is installed on macOS aarch64 with multiple protocol and backend features enabled including SMTP, IMAP, JMAP, Gmail, and msgraph support. The command completed successfully with exit code 0.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git revision unknown
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: /opt/homebrew/bin/himalaya --version; echo "---"; date '+%Y-%m-%d %H:%M %Z'
- Exit code 0, duration 538ms, no error
- Task ID: cron:4146a8cc1cca:6ed585e85cde42cca6e8393e5f9f86f6

## Concepts
- email client
- himalaya
- CLI tool
- version check

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
