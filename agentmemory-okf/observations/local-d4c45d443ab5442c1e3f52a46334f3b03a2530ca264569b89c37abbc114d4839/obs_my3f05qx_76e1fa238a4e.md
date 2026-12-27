---
type: CommandRun
title: Ran himalaya email client version and envelope list
description: Checked himalaya v2.1.0 and listed 15 recent email envelopes from default account
resource: agentmemory://observation/obs_my3f05qx_76e1fa238a4e
tags: ["himalaya email client", "envelope list", "IMAP/JMAP email", "commandrun"]
timestamp: 2026-12-25T20:00:09.753819+00:00
source: agentmemory
session_id: local-d4c45d443ab5442c1e3f52a46334f3b03a2530ca264569b89c37abbc114d4839
importance: 3
confidence: 1
---
# Summary

A terminal command checked the version of the himalaya CLI email client and listed the 15 most recent email envelopes from the default account. The command succeeded, showing himalaya v2.1.0 with multiple protocol backends and a table of recent emails dated 2026-12-25.

## Facts
- himalaya v2.1.0 built for macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: /opt/homebrew/bin/himalaya --version followed by envelope list --account default --page-size 15
- Exit code 0, no error, duration 3152ms
- Most recent email: ID 370258 "Don't Miss EMSORA: The 2-in-1 Heated EMS Muscle Care Tool" from Kickstarter Pledges at 2026-12-25 19:40+00:00 (63.23 KiB)
- 15 envelopes displayed with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE

## Concepts
- himalaya email client
- envelope list
- IMAP/JMAP email

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
