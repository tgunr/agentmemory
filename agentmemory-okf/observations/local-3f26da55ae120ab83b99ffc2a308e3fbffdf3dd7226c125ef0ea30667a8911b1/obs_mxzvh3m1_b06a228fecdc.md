---
type: CommandRun
title: Himalaya email client version and account check
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxzvh3m1_b06a228fecdc
tags: ["himalaya", "email client", "IMAP", "SMTP", "terminal command", "account configuration", "commandrun"]
timestamp: 2026-12-23T08:30:09.289291+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 3
confidence: 1
---
# Summary

Verified himalaya email client installation and configured accounts on macOS via terminal. The client reports version 2.1.0 with multiple backend features enabled, and two IMAP/SMTP accounts (default and gmail) are configured, with default set as the primary account.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Command exit code 0, duration 779ms, no error

## Concepts
- himalaya
- email client
- IMAP
- SMTP
- terminal command
- account configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
