---
type: CommandRun
title: Himalaya email client version and envelope list
description: Terminal command run via cron task
resource: agentmemory://observation/obs_mxxa8ohz_4d4efb806808
tags: ["himalaya email client", "IMAP/JMAP email", "cron job", "邮件客户端", "commandrun"]
timestamp: 2026-12-21T13:00:12.167533+00:00
source: agentmemory
session_id: local-4d6d44ad3be567399c3278ec546645ea7898a033c2b6878d3d48164f1f6c0864
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to check the himalaya email client version and list recent email envelopes from the default account. The client is v2.1.0 with broad protocol support including IMAP, JMAP, and Gmail. The output shows 15 recent emails, mostly from 2026-12-21, including newsletters and Proxmox backup cron notifications. This appears to be part of a scheduled cron task.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya, built on macOS aarch64
- Features enabled: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command ran: himalaya --version followed by himalaya envelope list --account default --page-size 15
- Task ID: cron:4146a8cc1cca:22f179ab8a954ca0a97838a1e06148ad
- Tool call ID: call_32dc398045ad7d2ae17eca73
- Command completed successfully in 1676ms with no errors
- Email list includes Medium digest, Houston Chronicle, Kickstargogo, Proxmox cron jobs, D-Wave, Internxt, Audible, USAA
- Email dates range from 2026-12-21 04:00-06:00 to 12:20+00:00

## Concepts
- himalaya email client
- IMAP/JMAP email
- cron job
- 邮件客户端

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
