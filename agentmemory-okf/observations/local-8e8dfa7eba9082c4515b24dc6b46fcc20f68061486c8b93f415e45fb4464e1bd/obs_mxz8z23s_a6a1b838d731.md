---
type: CommandRun
title: Listed Gmail INBOX emails via himalaya CLI
description: Cron task fetched 40 most recent email envelopes as JSON
resource: agentmemory://observation/obs_mxz8z23s_a6a1b838d731
tags: ["himalaya email CLI", "IMAP email enumeration", "Gmail INBOX", "JSON output parsing", "commandrun"]
timestamp: 2026-12-22T22:00:15.976534+00:00
source: agentmemory
session_id: local-8e8dfa7eba9082c4515b24dc6b46fcc20f68061486c8b93f415e45fb4464e1bd
importance: 5
confidence: 1
---
# Summary

A terminal command enumerated the 40 most recent Gmail INBOX messages using the himalaya email CLI, outputting JSON metadata including IDs, subjects, senders, recipients, dates, and sizes. The command completed successfully in 720ms under a cron-managed task. Visible messages show routine inbox traffic including personal replies, digest emails, and newsletters.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -m INBOX -s 40 --json
- Output truncated to last 6000 bytes via tail -c 6000
- Status: ok, duration 720ms, no error
- Task ID: cron:4146a8cc1cca:20d02b91cd674f25988246ce3cd0ce66
- Messages include Hermes Agent replies, Quora Digest, and Ground News newsletters dated 2026-12-22
- Recipient accounts observed: davec@polymicro.net and polymicro@gmail.com

## Concepts
- himalaya email CLI
- IMAP email enumeration
- Gmail INBOX
- JSON output parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
