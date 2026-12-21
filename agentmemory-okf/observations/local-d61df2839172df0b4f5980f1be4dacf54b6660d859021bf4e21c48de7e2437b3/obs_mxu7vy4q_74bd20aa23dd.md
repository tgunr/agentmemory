---
type: CommandRun
title: Himalaya email client version and envelope listing
description: Ran himalaya --version and envelope list for default and gmail accounts
resource: agentmemory://observation/obs_mxu7vy4q_74bd20aa23dd
tags: ["Himalaya email client", "IMAP/JMAP email synchronization", "cron job monitoring emails", "commandrun"]
timestamp: 2026-12-19T09:31:00.362840+00:00
source: agentmemory
session_id: local-d61df2839172df0b4f5980f1be4dacf54b6660d859021bf4e21c48de7e2437b3
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to check Himalaya email client version and list recent envelopes for two accounts. The output confirms Himalaya v2.1.0 is installed on macOS aarch64 with broad protocol support. The default account shows a mix of automated cron monitoring emails and commercial messages, indicating this is a personal email setup receiving system administration alerts.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Two email accounts configured: default and gmail
- Default account contains cron job emails from root@pve (syncoid-runner), marketing emails, and system monitoring alerts
- Command completed successfully in 1909ms with no errors
- Gmail account listing was requested but output was truncated

## Concepts
- Himalaya email client
- IMAP/JMAP email synchronization
- cron job monitoring emails

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
