---
type: CommandRun
title: Verified himalaya email client v2.1.0 and listed recent envelopes
description: Terminal command ran on macOS aarch64 via himalaya binary at /opt/homebrew/bin/himalaya
resource: agentmemory://observation/obs_my38ko57_50acca4c126e
tags: ["himalaya email client", "envelope list", "IMAP/JMAP email access", "メールクライアント", "commandrun"]
timestamp: 2026-12-25T17:00:09.403813+00:00
source: agentmemory
session_id: local-31413c47c5de16941cd2e7f23da773b03cbfd1cefbe3ef0ddb9eaf045d71b79b
importance: 3
confidence: 1
---
# Summary

A terminal command checked the installed version of the himalaya email client and listed the five most recent envelope entries from the default account. The output confirms himalaya v2.1.0 is functional on macOS aarch64 with IMAP/JMAP/SMTP support, and email access is working with recent messages dated 2026-12-25.

## Facts
- himalaya version v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Command: /opt/homebrew/bin/himalaya --version; himalaya envelope list --account default --page-size 5
- Listed 5 envelope entries, all dated 2026-12-25 (Christmas), senders include Nail Gun Depot, Atomm, EasyBacker, Bill O'Reilly, Tiiny
- Exit code 0, no error, duration 2324 ms
- Task ID: cron:4146a8cc1cca:e302d26f31a342cbb83f2ea9547a08ed

## Concepts
- himalaya email client
- envelope list
- IMAP/JMAP email access
- メールクライアント

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
