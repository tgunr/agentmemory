---
type: CommandRun
title: himalaya CLI version check and envelope list
description: Ran himalaya v2.1.0 envelope list on default email account via terminal
resource: agentmemory://observation/obs_my0fu5g2_e263fb33323f
tags: ["himalaya CLI", "email client", "IMAP envelope listing", "cron task", "commandrun"]
timestamp: 2026-12-23T18:00:10.514169+00:00
source: agentmemory
session_id: local-808cb8fe611cab1cdca7ff395aa7d97c6dfbcdacc508ccb34a432b893b6019f9
importance: 4
confidence: 1
---
# Summary

The terminal tool executed a himalaya version check followed by an envelope list for the default email account. The command succeeded, confirming himalaya v2.1.0 is available with multiple backend features, and retrieved 20 recent email messages with metadata including subject, sender, date, and size.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git unknown
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: himalaya envelope list --account default --page-size 20
- Listed 20 email envelopes (IDs 370070-370085) from default account
- Task ID: cron:4146a8cc1cca:32617d8d69374bcb91514344ecd59b97
- Duration 1925ms, status ok, no error

## Concepts
- himalaya CLI
- email client
- IMAP envelope listing
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
