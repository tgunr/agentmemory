---
type: CommandRun
title: himalaya v2.1.0 lists 10 email envelopes from default account
description: Terminal command run on macOS aarch64 as part of cron task
resource: agentmemory://observation/obs_my3ppyuh_b34e3d3c0288
tags: ["himalaya email client", "IMAP envelope listing", "macOS aarch64", "mail user agent (MUA)", "commandrun"]
timestamp: 2026-12-26T01:00:10.025449+00:00
source: agentmemory
session_id: local-8b693cfe6c83c7ab52f13bb6fc8248a98b532e13610c80b37a1ed544c77394ef
importance: 3
confidence: 1
---
# Summary

A terminal command verified the himalaya email client version (v2.1.0) and retrieved the 10 most recent envelopes from the default mail account. The mailbox contains a mix of personal correspondence, automated cron job notifications from syncoid-runner, and holiday marketing emails dated December 25, 2026. The operation completed successfully with exit code 0.

## Facts
- himalaya version 2.1.0 installed at /opt/homebrew/bin/himalaya with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64; git revision unknown
- Listed 10 envelopes (IDs 370257-370266) from default account, page size 10
- Senders include Brian Roemmele, davec@carltontc.com (syncoid-runner cron jobs), Facebook, DIY Road Cases Store, Northridge Recommendation Posts, Kickstarter Pledges, ACME DOLL
- Email dates cluster around 2026-12-25 with various timezones
- Command completed successfully with exit code 0 and duration 3446ms

## Concepts
- himalaya email client
- IMAP envelope listing
- macOS aarch64
- mail user agent (MUA)

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
