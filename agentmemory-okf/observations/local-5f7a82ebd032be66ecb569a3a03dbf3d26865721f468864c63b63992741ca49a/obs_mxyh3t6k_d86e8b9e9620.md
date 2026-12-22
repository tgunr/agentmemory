---
type: CommandRun
title: Himalaya v2.1.0 version and account check
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxyh3t6k_d86e8b9e9620
tags: ["email client CLI", "IMAP SMTP account configuration", "himalaya", "commandrun"]
timestamp: 2026-12-22T09:00:08.444305+00:00
source: agentmemory
session_id: local-5f7a82ebd032be66ecb569a3a03dbf3d26865721f468864c63b63992741ca49a
importance: 3
confidence: 1
---
# Summary

The post_tool_call hook captured a terminal execution of himalaya --version and himalaya account list. The CLI reports version 2.1.0 on macOS aarch64 with multiple protocol backends compiled in. Two email accounts are configured, with the default account set as the primary imap/smtp backend.

## Facts
- himalaya CLI version 2.1.0 located at /opt/homebrew/bin/himalaya
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build target: macOS aarch64; git revision unknown
- Configured accounts: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Terminal command exited with code 0 after 710ms duration

## Concepts
- email client CLI
- IMAP SMTP account configuration
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
