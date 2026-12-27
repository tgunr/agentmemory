---
type: CommandRun
title: Himalaya CLI version check via terminal
description: Verified himalaya email client binary and system date
resource: agentmemory://observation/obs_my46v993_9dabdbb9b29f
tags: ["himalaya", "email client", "CLI version check", "macOS aarch64", "IMAP/SMTP/JMAP", "commandrun"]
timestamp: 2026-12-26T09:00:10.263175+00:00
source: agentmemory
session_id: local-a045fdcc4cfb3a966609d0bdfcfd26eee003f921608076548abe57958c44118e
importance: 2
confidence: 1
---
# Summary

A terminal command was run to check the version of the himalaya email client at /opt/homebrew/bin/himalaya. The binary returned version v2.1.0 with multiple protocol and backend features enabled, built for macOS aarch64, alongside the current system date in CST. The command completed successfully with exit code 0.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya --version; echo "---"; date "+%Y-%m-%d %H:%M %Z"
- Himalaya version: v2.1.0
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- System date: 2026-12-26 03:00 CST
- Exit code: 0, duration: 1941ms, no error

## Concepts
- himalaya
- email client
- CLI version check
- macOS aarch64
- IMAP/SMTP/JMAP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
