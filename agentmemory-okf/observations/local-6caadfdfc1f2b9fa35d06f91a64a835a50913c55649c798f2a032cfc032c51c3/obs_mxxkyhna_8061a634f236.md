---
type: CommandRun
title: Himalaya CLI lists 20 emails from default account
description: Ran himalaya v2.1.0 envelope list via terminal
resource: agentmemory://observation/obs_mxxkyhna_8061a634f236
tags: ["Himalaya CLI", "email client", "IMAP", "JMAP", "command-line email", "commandrun"]
timestamp: 2026-12-21T18:00:12.502259+00:00
source: agentmemory
session_id: local-6caadfdfc1f2b9fa35d06f91a64a835a50913c55649c798f2a032cfc032c51c3
importance: 3
confidence: 1
---
# Summary

The terminal command executed successfully, displaying himalaya v2.1.0 version info and a table of 20 recent email envelopes from the default account. The output shows various senders, dates, and message sizes, confirming the CLI email client is functional and configured with multiple backend supports including IMAP, JMAP, and Gmail.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; himalaya envelope list --account default --page-size 20
- Himalaya version: v2.1.0 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64
- Listed 20 envelopes with IDs 369894 down to 369871 (output truncated)
- Sample senders include Cash App, Politicrossing, Robinhood, Product Hunt Daily, ROCKLER, Bill O'Reilly
- Email dates range from 2026-12-20 to 2026-12-21
- Task ID: cron:4146a8cc1cca:bece2bb11b444fd58ab9292882183b7b, duration: 2182ms

## Concepts
- Himalaya CLI
- email client
- IMAP
- JMAP
- command-line email

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
