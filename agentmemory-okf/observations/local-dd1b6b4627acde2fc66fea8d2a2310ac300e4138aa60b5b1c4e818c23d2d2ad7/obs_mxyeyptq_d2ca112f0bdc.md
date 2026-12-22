---
type: CommandRun
title: himalaya email client lists envelopes for default account
description: Terminal command ran himalaya --version and envelope list for account default
resource: agentmemory://observation/obs_mxyeyptq_d2ca112f0bdc
tags: ["himalaya", "CLI email client", "envelope list", "IMAP/SMTP email", "commandrun"]
timestamp: 2026-12-22T08:00:11.582111+00:00
source: agentmemory
session_id: local-dd1b6b4627acde2fc66fea8d2a2310ac300e4138aa60b5b1c4e818c23d2d2ad7
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya v2.1.0 to check its version and list the first 25 email envelopes for the default account. The output displays a formatted table of recent emails including system monitoring alerts, cron job notifications, marketing messages, and SEC filings, confirming the email CLI is functional on macOS aarch64.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 | head -50
- Output table shows envelope ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Sample emails include Sanoid/Syncoid monitoring alerts from root, Harbor Freight marketing, cron syncoid-runner jobs from davec@carltontc.com, D-Wave SEC filing, and Houston Chronicle newsletter

## Concepts
- himalaya
- CLI email client
- envelope list
- IMAP/SMTP email

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
