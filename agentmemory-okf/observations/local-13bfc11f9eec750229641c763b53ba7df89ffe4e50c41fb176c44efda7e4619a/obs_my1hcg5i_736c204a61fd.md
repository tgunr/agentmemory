---
type: CommandRun
title: Himalaya email client version check and envelope list
description: Terminal command listing 25 emails from default account
resource: agentmemory://observation/obs_my1hcg5i_736c204a61fd
tags: ["Himalaya email client", "email envelope list", "imap/jmap mail access", "syncoid/sanoid ZFS replication monitoring", "commandrun"]
timestamp: 2026-12-24T11:30:09.990671+00:00
source: agentmemory
session_id: local-13bfc11f9eec750229641c763b53ba7df89ffe4e50c41fb176c44efda7e4619a
importance: 4
confidence: 1
---
# Summary

A terminal command checked the Himalaya email client version and listed the first 25 envelopes from the default account. The command succeeded, showing Himalaya v2.1.0 with multiple backend features enabled. The email list includes cron job notifications from syncoid-runner, system monitoring alerts from root, and various commercial emails, providing insight into the user's mail activity and backup operations.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Command ran: himalaya --version followed by himalaya envelope list --account default --page-size 25
- Command completed successfully with status ok, duration 1800ms, no errors
- Email list shows messages from davec@carltontc.com, root, Navigraph News, USAA, Affinity, ACME DOLL, Beamer for Mac, Josh from Softorino Inc.
- Subjects include Cron syncoid-runner jobs, AIRAC Cycle 2613, debit alerts, sanoid/syncoid monitoring warnings and critical issues
- Email dates range from 2026-12-23 to 2026-12-24, sizes from 57 KiB to 106.66 KiB
- Task ID: cron:4146a8cc1cca:9d32114249e249b5a4a6ab4329a6249c

## Concepts
- Himalaya email client
- email envelope list
- imap/jmap mail access
- syncoid/sanoid ZFS replication monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
