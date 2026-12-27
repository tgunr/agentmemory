---
type: CommandRun
title: Himalaya CLI v2.1.0 lists 15 emails from default account
description: Terminal command execution querying email inbox via himalaya
resource: agentmemory://observation/obs_mxypojbc_120d3b2bbbad
tags: ["Himalaya email CLI", "IMAP/SMTP client", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T13:00:12.360574+00:00
source: agentmemory
session_id: local-bd8a8503663b588e98ae1f5c772f397269fc3cd085ba72bb9d34e12c797cf82e
importance: 3
confidence: 1
---
# Summary

The agent ran the himalaya email CLI to check its version and list the 15 most recent emails from the default account. The output confirms himalaya v2.1.0 is installed on macOS aarch64 with support for multiple protocols including IMAP, SMTP, JMAP, and Gmail. The inbox contains a mix of newsletters, security alerts, and system cron notifications dated 2026-12-22.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; /opt/homebrew/bin/himalaya envelope list --account default --page-size 15 2&>1 | tail -40
- Himalaya version v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64
- Listed 15 emails (IDs 369930-369944) from senders including Kickstarter, Medium, Readwise, D-Wave, USAA, TikTok Shop, Chase
- Command completed successfully in 2052ms with no errors

## Concepts
- Himalaya email CLI
- IMAP/SMTP client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
