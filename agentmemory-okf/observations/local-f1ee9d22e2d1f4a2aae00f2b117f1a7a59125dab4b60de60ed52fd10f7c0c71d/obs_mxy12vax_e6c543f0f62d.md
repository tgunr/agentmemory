---
type: CommandRun
title: Read Gmail message 114846 via himalaya
description: Terminal command read email message ID 114846 from Gmail account
resource: agentmemory://observation/obs_mxy12vax_e6c543f0f62d
tags: ["himalaya email client", "Gmail", "Google Payments notification", "commandrun"]
timestamp: 2026-12-22T01:31:30.681573+00:00
source: agentmemory
session_id: local-f1ee9d22e2d1f4a2aae00f2b117f1a7a59125dab4b60de60ed52fd10f7c0c71d
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email client to read Gmail message 114846, returning a Google Payments notification that davec@polymicro.net was removed as a payments user from profile DAVID ALAN CARLTON (ID: 2358-4140-4552). The command completed successfully with exit code 0 in 680ms.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account gmail 114846
- Email from Google Payments <payments-noreply@google.com> to davec@polymicro.net
- Subject: You've been removed as a Google payments user for DAVID ALAN CARLTON
- Payments profile ID: 2358-4140-4552
- Exit code 0, duration 680ms, no error
- Task ID: cron:4146a8cc1cca:50aaa88703fb4dde8c3233e6274a00fb

## Concepts
- himalaya email client
- Gmail
- Google Payments notification

_Importance: 3 · Confidence: 1_
