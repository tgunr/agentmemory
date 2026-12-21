---
type: CommandRun
title: Check himalaya email client version
description: Ran /opt/homebrew/bin/himalaya --version via terminal tool
resource: agentmemory://observation/obs_mxw8qbnd_518ea4e89c66
tags: ["himalaya", "email client", "CLI version check", "commandrun"]
timestamp: 2026-12-20T19:30:09.913006+00:00
source: agentmemory
session_id: local-53a11f686eaf6c86c549c8d1e6482f2948e96f9694432f48f3446d2f14aa0212
importance: 3
confidence: 1
---
# Summary

Executed himalaya --version to verify the email client installation. The output confirms version 2.1.0 with multiple protocol and backend features compiled in, running on macOS aarch64.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macOS aarch64, git revision unknown
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command exited with code 0, duration 640ms, no error

## Concepts
- himalaya
- email client
- CLI version check

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
