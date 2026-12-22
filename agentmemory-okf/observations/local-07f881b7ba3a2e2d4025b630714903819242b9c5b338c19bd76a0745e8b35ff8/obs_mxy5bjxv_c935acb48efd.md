---
type: CommandRun
title: Himalaya version check and envelope listing
description: Ran himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_mxy5bjxv_c935acb48efd
tags: ["CLI email client", "himalaya", "email envelope listing", "commandrun"]
timestamp: 2026-12-22T03:30:14.323770+00:00
source: agentmemory
session_id: local-07f881b7ba3a2e2d4025b630714903819242b9c5b338c19bd76a0745e8b35ff8
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to check himalaya version and list the 25 most recent email envelopes from the default account. The CLI email client is version 2.1.0 on macOS aarch64 with multiple backend protocols enabled. Output shows a mix of system cron notifications, financial filings, newsletters, and e-commerce order emails.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git revision unknown
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Listed 25 most recent envelopes from default account
- Emails include cron jobs from root@pve, D-Wave SEC filing, newsletters, Amazon orders, Aikido digest
- Command completed successfully in 2276ms

## Concepts
- CLI email client
- himalaya
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
