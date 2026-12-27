---
type: CommandRun
title: Himalaya email envelope list (15 recent)
description: Routine inbox check via himalaya v2.1.0 on default account
resource: agentmemory://observation/obs_mxz1gwdq_6c8b0abaf2d1
tags: ["himalaya CLI", "email envelope listing", "cron email check", "commandrun"]
timestamp: 2026-12-22T18:30:11.438012+00:00
source: agentmemory
session_id: local-f19099a9aac7518e0ffa1ed2ffebbbf05c366c00bc5551fce6e5e62bfe75d931
importance: 2
confidence: 1
---
# Summary

Ran a routine email inbox listing via the himalaya CLI on the default account, retrieving the 15 most recent envelopes. All entries are dated 2026-12-22 and span marketing, newsletter, delivery notification, and alert senders; no errors occurred.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 15
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya (macos aarch64, supports smtp/imap/jmap/gmail/maildir)
- Returned 15 envelopes, IDs 369970 through 369984, dated 2026-12-22
- Senders include Veterans Benefits Administration, Politicrossing, Monk JCB, Melvin (Capital of One), Amazon.com, DAV, 2026 Wellness, Kickstargogo, ACME DOLL, AAA Insurance, EasyBacker, Ryan Allis, GoDaddy Renewals, Bill O'Reilly, CL Search Alerts
- Exit code 0, no errors; output ~1592ms

## Concepts
- himalaya CLI
- email envelope listing
- cron email check

_Importance: 2 · Confidence: 1_
