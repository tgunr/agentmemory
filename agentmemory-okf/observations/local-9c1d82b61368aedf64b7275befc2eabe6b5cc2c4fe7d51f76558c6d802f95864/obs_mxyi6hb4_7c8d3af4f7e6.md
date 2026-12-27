---
type: CommandRun
title: Himalaya email client envelope listing for default and gmail accounts
description: Terminal command ran himalaya v2.1.0 to list recent emails
resource: agentmemory://observation/obs_mxyi6hb4_7c8d3af4f7e6
tags: ["email client CLI", "himalaya", "IMAP/JMAP envelope listing", "commandrun"]
timestamp: 2026-12-22T09:30:12.640973+00:00
source: agentmemory
session_id: local-9c1d82b61368aedf64b7275befc2eabe6b5cc2c4fe7d51f76558c6d802f95864
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to check the version of himalaya email client and list recent email envelopes from two accounts (default and gmail). The command succeeded, showing 15 emails in the default account with various subjects including security alerts, monitoring notifications, and promotional emails. The gmail section header appeared but output was truncated before showing its contents.

## Facts
- Himalaya v2.1.0 built for macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command listed envelopes for "default" account (15 emails, page-size 15) and "gmail" account
- Default account emails included: Chase security alert, Public Surplus auctions, Readwise Books welcome, Sanoid/Syncoid monitoring warnings, Harbor Freight deals, cron syncoid-runner emails, Houston Chronicle, DIY Road Cases, Aikido Security digest
- Command completed successfully with no errors, duration 2399ms
- Task ID: cron:4146a8cc1cca:525c7f708acc4a34885e8269849bf968, Tool call ID: call_6fe6c8221d2962be6f9f2d14d

## Concepts
- email client CLI
- himalaya
- IMAP/JMAP envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
