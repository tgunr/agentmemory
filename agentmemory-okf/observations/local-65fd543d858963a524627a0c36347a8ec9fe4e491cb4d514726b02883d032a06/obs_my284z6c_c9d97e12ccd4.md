---
type: CommandRun
title: himalaya email CLI version and envelope listing
description: Terminal command executed himalaya --version and envelope list on default account
resource: agentmemory://observation/obs_my284z6c_c9d97e12ccd4
tags: ["email CLI", "himalaya", "IMAP envelope listing", "cron notifications", "commandrun"]
timestamp: 2026-12-25T00:00:11.028161+00:00
source: agentmemory
session_id: local-65fd543d858963a524627a0c36347a8ec9fe4e491cb4d514726b02883d032a06
importance: 3
confidence: 1
---
# Summary

The terminal executed himalaya to check its version and list recent email envelopes from the default account. Himalaya v2.1.0 is installed on macOS aarch64 with support for multiple backends including IMAP, JMAP, Gmail, and maildir. The envelope list returned 25 recent emails including system cron notifications from syncoid-runner and various personal and marketing messages.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64; features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 | tail -40
- Listed email envelopes with IDs ranging from 370184 to 370199
- Includes cron notifications from syncoid-runner for datasets alpha/documentation, beta/zips, alpha/www, beta/3cl
- Command completed successfully in 2013ms with no errors

## Concepts
- email CLI
- himalaya
- IMAP envelope listing
- cron notifications

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
