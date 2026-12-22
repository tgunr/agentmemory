---
type: CommandRun
title: Himalaya email client version check and envelope listing
description: Terminal command executed: himalaya --version and envelope list
resource: agentmemory://observation/obs_mxwd0ov0_0633828dfdf4
tags: ["himalaya", "email client", "IMAP", "command line", "commandrun"]
timestamp: 2026-12-20T21:30:12.060803+00:00
source: agentmemory
session_id: local-a74b66845761bfc2591497f20a1d821ae7b973123fd4429a8e74607357e4c091
importance: 3
confidence: 1
---
# Summary

The terminal command ran successfully, displaying himalaya email client v2.1.0 installed on macOS aarch64 with multiple backend protocol support. It then listed recent email envelopes from the default account, showing message IDs, subjects, senders, dates, and sizes including system cron notifications and various commercial emails.

## Facts
- himalaya v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25
- Listed emails include cron syncoid-runner jobs, IMDb sign-in, USAA bill, Kickstarter, Product Hunt, and others
- Status: ok, duration 1242ms

## Concepts
- himalaya
- email client
- IMAP
- command line

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
