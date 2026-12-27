---
type: CommandRun
title: Himalaya CLI version check via terminal
description: Ran /opt/homebrew/bin/himalaya --version and date
resource: agentmemory://observation/obs_mxysw7zd_f846967a2456
tags: ["CLI tool version check", "Himalaya email client", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T14:30:09.769947+00:00
source: agentmemory
session_id: local-a4b5499cbcd9bcac265afae8bf9243181981dfb08c28b8c8362285fe0c3e24f5
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to check the version of the Himalaya email client installed via Homebrew on macOS. The command completed successfully, confirming Himalaya v2.1.0 with multiple protocol and backend features enabled (SMTP, IMAP, JMAP, Gmail, Msgraph, Maildir, etc.). The system date was also printed, showing CST timezone.

## Facts
- Tool name: terminal
- Command: /opt/homebrew/bin/himalaya --version; echo "---"; date
- Himalaya version: v2.1.0
- Build: macos aarch64
- Features enabled: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Git revision: unknown
- System date: Tue Dec 22 08:30:09 CST 2026
- Exit code: 0, status: ok, no error

## Concepts
- CLI tool version check
- Himalaya email client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
