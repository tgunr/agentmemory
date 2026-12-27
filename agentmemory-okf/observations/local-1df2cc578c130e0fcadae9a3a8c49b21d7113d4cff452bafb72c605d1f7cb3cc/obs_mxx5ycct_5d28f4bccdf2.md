---
type: CommandRun
title: Himalaya email client version and envelope list query
description: Terminal executed himalaya --version and envelope list --account default --page-size 30
resource: agentmemory://observation/obs_mxx5ycct_5d28f4bccdf2
tags: ["himalaya email client", "terminal command execution", "email envelope listing", "commandrun"]
timestamp: 2026-12-21T11:00:11.405853+00:00
source: agentmemory
session_id: local-1df2cc578c130e0fcadae9a3a8c49b21d7113d4cff452bafb72c605d1f7cb3cc
importance: 3
confidence: 1
---
# Summary

A terminal command queried the himalaya email client version and listed envelopes from the default account. The output confirms himalaya v2.1.0 is installed on macOS aarch64 with multiple backend features enabled, and displays recent emails including Proxmox VE syncoid cron alerts and various service notifications.

## Facts
- Command: /opt/homebrew/bin/himalaya --version and envelope list for default account
- Himalaya v2.1.0 built for macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command completed successfully in 1573ms with status ok and no errors
- Output lists emails from USAA, Robinhood, Ollama, root, and syncoid cron notifications
- Task ID: cron:4146a8cc1cca:94819f18c9d74bae9d7e80c7fffe4c41

## Concepts
- himalaya email client
- terminal command execution
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
