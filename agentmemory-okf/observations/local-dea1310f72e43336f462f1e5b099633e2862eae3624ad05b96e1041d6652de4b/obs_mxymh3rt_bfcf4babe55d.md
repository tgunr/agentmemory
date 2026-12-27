---
type: CommandRun
title: Himalaya email client version check and envelope listing
description: Terminal command run to verify himalaya installation and list default account envelopes
resource: agentmemory://observation/obs_mxymh3rt_bfcf4babe55d
tags: ["himalaya email client", "IMAP/JMAP email protocol", "envelope listing", "macOS aarch64", "commandrun"]
timestamp: 2026-12-22T11:30:26.777000+00:00
source: agentmemory
session_id: local-dea1310f72e43336f462f1e5b099633e2862eae3624ad05b96e1041d6652de4b
importance: 3
confidence: 1
---
# Summary

The agent executed a terminal command to check the himalaya email client version and list 15 recent envelopes from the default account. The client is version 2.1.0 on macOS aarch64 with broad protocol support including IMAP, JMAP, and Gmail. The envelope listing shows a mix of order confirmations, security alerts, cron job notifications, and marketing emails from December 21-22, 2026.

## Facts
- himalaya v2.1.0 installed on macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: himalaya envelope list --account default --page-size 15
- Task ID: cron:4146a8cc1cca:32f58343612147b8b66672a57ee4c5f4
- Most recent email: Order confirmed from TikTok Shop at 2026-12-22 10:23+00:00 (ID 369937)
- Multiple cron syncoid-runner notifications from davec@carltontc.com for various ZFS datasets
- Command completed successfully with status ok and duration 1566ms

## Concepts
- himalaya email client
- IMAP/JMAP email protocol
- envelope listing
- macOS aarch64

_Importance: 3 · Confidence: 1_
