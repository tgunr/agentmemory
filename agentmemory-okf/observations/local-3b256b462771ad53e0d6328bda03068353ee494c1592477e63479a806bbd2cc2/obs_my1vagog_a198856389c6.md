---
type: CommandRun
title: Read Apple iCloud sign-in alert and T-Mobile SIM change emails
description: himalaya message read for IDs 370174 and 370173 on the default account
resource: agentmemory://observation/obs_my1vagog_a198856389c6
tags: ["himalaya email CLI", "email message read", "Apple account security alert", "SIM change notification", "cron task", "commandrun"]
timestamp: 2026-12-24T18:00:31.984067+00:00
source: agentmemory
session_id: local-3b256b462771ad53e0d6328bda03068353ee494c1592477e63479a806bbd2cc2
importance: 7
confidence: 1
---
# Summary

A cron task used the himalaya email CLI to read two recent messages from the default account. One is an Apple alert about signing into iCloud on an iPhone 18 Pro, and the other is a T-Mobile confirmation that the SIM was changed. Together these are security-relevant account and device events that may warrant verification.

## Facts
- Command ran /opt/homebrew/bin/himalaya message read 370174 and 370173 with --account default, piped through head, exit code 0, duration 2189 ms.
- Message 370174 is from Apple noreply@email.apple.com to davec@mac.com, subject "Your Apple Account was used to sign in to iCloud on an iPhone 18 Pro.", dated Thu, 24 Dec 2026 16:26:41 +0000 (Dec 24, 2026, 8:26 AM PST), text/plain 762 B quoted-printable; it advises visiting account.apple.com and changing the password if the sign-in was unfamiliar.
- Message 370173 is from T-Mobile USA donotreply@notifications.t-mobile.com to DAVEC@MAC.COM, subject "SUCCESS: Your SIM has been changed", dated Thu, 24 Dec 2026 11:21:53 -0500, text/html 15.44 KiB quoted-printable, with title "You're now up to date."
- Task ID cron:4146a8cc1cca:51e5c297e50447feb28906c010556c25, tool_call_id call_2dee3a23c0a8d7b58840cc8d, status ok with no error.

## Concepts
- himalaya email CLI
- email message read
- Apple account security alert
- SIM change notification
- cron task

_Importance: 7 · Confidence: 1_
