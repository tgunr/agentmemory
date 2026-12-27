---
type: CommandRun
title: himalaya CLI lists latest 20 email envelopes
description: Ran /opt/homebrew/bin/himalaya --version and envelope list --account default -s 20
resource: agentmemory://observation/obs_mxxcdsys_1db397e0e7b3
tags: ["himalaya CLI", "email envelope listing", "terminal command", "commandrun"]
timestamp: 2026-12-21T14:00:10.468329+00:00
source: agentmemory
session_id: local-ba5c97aa95cb0508cc2d7012fb127150df46270bc7fc6e502d5259ffa1f2598a
importance: 3
confidence: 1
---
# Summary

Executed the himalaya email CLI to report its version and list the 20 most recent envelopes from the default account. The binary is v2.1.0 on macOS aarch64 with SMTP, IMAP, JMAP, Gmail, and other backend support enabled. The output rendered a table of recent messages spanning newsletters, promotions, and system cron notifications.

## Facts
- himalaya version v2.1.0 built for macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default -s 20 2>&1 | tail -30
- Task ID: cron:4146a8cc1cca:44e227c65b894232929d69d3d0c25402; duration 1826ms; status ok; no error
- Listed 20 envelopes with IDs from 369852 down to 369837+, including senders like Tractor Supply Company, USPS, SiriusXM, BackerHome, Medium, and cron alerts
- Most recent message ID 369852 from Tractor Supply Company dated 2026-12-21 13:48+00:00, size 102.85 KiB

## Concepts
- himalaya CLI
- email envelope listing
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
