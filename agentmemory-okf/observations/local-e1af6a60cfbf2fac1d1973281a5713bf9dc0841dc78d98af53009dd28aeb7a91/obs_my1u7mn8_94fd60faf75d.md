---
type: CommandRun
title: Listed mailbox envelopes via himalaya CLI
description: Ran himalaya envelope list on default account with page-size 200, formatting FROM | SUBJECT | DATE columns
resource: agentmemory://observation/obs_my1u7mn8_94fd60faf75d
tags: ["himalaya email client CLI", "mailbox envelope listing", "awk field parsing", "cron job notifications", "syncoid zfs replication cleanup", "commandrun"]
timestamp: 2026-12-24T17:30:20.132767+00:00
source: agentmemory
session_id: local-e1af6a60cfbf2fac1d1973281a5713bf9dc0841dc78d98af53009dd28aeb7a91
importance: 3
confidence: 1
---
# Summary

An himalaya mail client command listed the first 200 envelopes of the default account with sender, subject, and date. The listing showed routine inbox traffic (account alerts, shopping, cron job notifications) that could support inbox triage or follow-up searching.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 200 piped through awk -F'┆' (fields 4/3/5 for FROM/SUBJECT/DATE) and sed 's/  */ /g'
- Output listed ~200 emails with dates around 2026-12-24, including Apple sign-in alert on iPhone 18 Pro, T-Mobile SIM change, USAA debit alerts, and shopping/promo emails
- Cron notifications from davec@carltontc.com appeared for /usr/local/bin/syncoid-runner --cleanup --dataset beta/design and rpool/ROOT/pve-1, plus an /etc/cron.daily run-parts job
- Output was truncated after roughly 30 entries in the observation

## Concepts
- himalaya email client CLI
- mailbox envelope listing
- awk field parsing
- cron job notifications
- syncoid zfs replication cleanup

_Importance: 3 · Confidence: 1_
