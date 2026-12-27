---
type: CommandRun
title: Himalaya email client version check and envelope list
description: Terminal command listing recent emails from default account
resource: agentmemory://observation/obs_my2m2h9m_02d57d24d58e
tags: ["himalaya", "email client", "IMAP", "terminal command", "commandrun"]
timestamp: 2026-12-25T06:30:09.130455+00:00
source: agentmemory
session_id: local-2db4eaf435a32300c7cd0754d82e3c2a34ce4414943758ffae9efd723a6e4053
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to check Himalaya version and list recent email envelopes from the default account. The command succeeded, confirming Himalaya v2.1.0 is operational with IMAP/SMTP/JMAP support, and displayed 25 recent emails with metadata including IDs, subjects, senders, dates, and sizes.

## Facts
- Tool: terminal, duration: 2356ms, status: ok, no error
- Himalaya v2.1.0 installed on macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: /opt/homebrew/bin/himalaya --version and envelope list --account default --page-size 25
- Listed 25 recent emails including Sanoid/Syncoid monitoring alerts, USAA Bank notification, Instagram follow alert, cron syncoid-runner jobs, and various newsletters
- Task ID: cron:4146a8cc1cca:ab51521feb17411c87fd3cc85ff520ba

## Concepts
- himalaya
- email client
- IMAP
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
