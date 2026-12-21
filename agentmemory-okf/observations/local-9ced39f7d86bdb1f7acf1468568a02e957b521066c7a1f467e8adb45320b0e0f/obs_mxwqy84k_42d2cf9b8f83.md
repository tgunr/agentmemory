---
type: CommandRun
title: Himalaya email client version check and envelope listing
description: Terminal command run via cron task
resource: agentmemory://observation/obs_mxwqy84k_42d2cf9b8f83
tags: ["email client", "Himalaya CLI", "IMAP", "JMAP", "cron job", "commandrun"]
timestamp: 2026-12-21T04:00:11.684504+00:00
source: agentmemory
session_id: local-9ced39f7d86bdb1f7acf1468568a02e957b521066c7a1f467e8adb45320b0e0f
importance: 3
confidence: 1
---
# Summary

A terminal command checked Himalaya CLI version and listed 5 recent email envelopes from the default account. The email client v2.1.0 supports multiple protocols including IMAP, JMAP, and Gmail. The operation succeeded as part of a cron task.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64; features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command exited with code 0; listed 5 email envelopes from default account
- Task ID: cron:4146a8cc1cca:6d01773d43b74f69bec7eb1fce17e71a

## Concepts
- email client
- Himalaya CLI
- IMAP
- JMAP
- cron job

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
