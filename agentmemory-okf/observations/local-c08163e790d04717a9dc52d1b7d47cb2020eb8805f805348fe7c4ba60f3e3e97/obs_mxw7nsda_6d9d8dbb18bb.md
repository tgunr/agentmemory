---
type: CommandRun
title: Check himalaya email client version
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxw7nsda_6d9d8dbb18bb
tags: ["himalaya email client", "terminal command execution", "feature flags smtp imap jmap gmail", "macOS aarch64 build", "commandrun"]
timestamp: 2026-12-20T19:00:11.998760+00:00
source: agentmemory
session_id: local-c08163e790d04717a9dc52d1b7d47cb2020eb8805f805348fe7c4ba60f3e3e97
importance: 2
confidence: 1
---
# Summary

A terminal command was run to verify the himalaya email client version and print the system date. It completed successfully in 581 ms with exit code 0, showing himalaya v2.1.0 built for macOS aarch64 with feature flags for SMTP, IMAP, JMAP, Gmail, and multiple directory/message backends enabled.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; echo "---"; date
- Tool: terminal, exit code: 0, duration: 581 ms, status: ok
- Himalaya v2.1.0, build: macos aarch64, git: unknown
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- System date: Sun Dec 20 13:00:11 CST 2026

## Concepts
- himalaya email client
- terminal command execution
- feature flags smtp imap jmap gmail
- macOS aarch64 build

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
