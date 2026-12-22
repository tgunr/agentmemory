---
type: CommandRun
title: himalaya CLI version and envelope list retrieved
description: Ran himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_mxwwb5l2_b22ce0b61fe8
tags: ["himalaya email client", "IMAP", "cron monitoring email", "commandrun"]
timestamp: 2026-12-21T06:30:12.998243+00:00
source: agentmemory
session_id: local-85be76470496b0e888f012165e04299515a908b1841f333a9ba6f678bf9d2250
importance: 5
confidence: 1
---
# Summary

The terminal tool executed a two-part command checking the himalaya email client version and listing recent envelopes. Himalaya v2.1.0 is confirmed installed with broad protocol support including IMAP, JMAP, and Gmail. The envelope output shows a mix of system monitoring emails from Sanoid/Syncoid and cron jobs alongside personal and commercial messages.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macos aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Listed last 50 envelopes from account default with page-size 40
- Most recent emails include Sanoid/Syncoid monitoring alerts, cron syncoid-runner notifications, FedEx shipment, and marketing mail
- Command completed successfully in 1547ms with no error

## Concepts
- himalaya email client
- IMAP
- cron monitoring email

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
