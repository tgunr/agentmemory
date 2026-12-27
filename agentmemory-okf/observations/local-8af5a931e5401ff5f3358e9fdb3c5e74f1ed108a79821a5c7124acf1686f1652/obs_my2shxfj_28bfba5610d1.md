---
type: CommandRun
title: Himalaya email client version and envelope list
description: Terminal command checked himalaya version and listed 10 email envelopes from default account
resource: agentmemory://observation/obs_my2shxfj_28bfba5610d1
tags: ["Himalaya email client", "IMAP/JMAP envelope listing", "email CLI tooling", "Sanoid/Syncoid monitoring", "commandrun"]
timestamp: 2026-12-25T09:30:07.615156+00:00
source: agentmemory
session_id: local-8af5a931e5401ff5f3358e9fdb3c5e74f1ed108a79821a5c7124acf1686f1652
importance: 3
confidence: 1
---
# Summary

A terminal command verified the himalaya email CLI installation (v2.1.0, macOS aarch64) and retrieved the first 10 email envelopes from the default account. The output confirms himalaya supports multiple protocols (IMAP, JMAP, Gmail, MS Graph, Maildir) and shows recent mail including system monitoring alerts from Sanoid/Syncoid and cron jobs from a Proxmox host (root@pve).

## Facts
- Command: /opt/homebrew/bin/himalaya --version followed by himalaya envelope list --account default --page-size 10
- Himalaya v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Command exit code: 0, duration 1177ms, no errors
- 10 envelopes listed including Sanoid/Syncoid monitoring alerts, USAA Bank, Instagram, cron syncoid-runner jobs, and Houston Chronicle newsletter
- Email dates range from 2026-12-24 to 2026-12-25 with various timezone offsets

## Concepts
- Himalaya email client
- IMAP/JMAP envelope listing
- email CLI tooling
- Sanoid/Syncoid monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
