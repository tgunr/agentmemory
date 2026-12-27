---
type: CommandRun
title: Retrieved newest Gmail Sent Mail via IMAP
description: Python imaplib script connected to imap.gmail.com:993 and fetched latest email body
resource: agentmemory://observation/obs_mtojc1j7_18314b715ce6
tags: ["IMAP", "imaplib", "Gmail", "BODY.PEEK", "email retrieval", "commandrun"]
timestamp: 2026-09-05T15:26:00.638514+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

A Python script using imaplib connected to Gmail over IMAPS, authenticated, selected the Sent Mail folder, and fetched the most recent message's full body. The email was a test message with subject "hermes bodytest 10:33" containing two body lines. This verifies IMAP read access and email retrieval from the sent folder.

## Facts
- Connected to imap.gmail.com port 993 using IMAP4_SSL
- Authenticated as davec@polymicro.net
- Selected folder "[Gmail]/Sent Mail"
- Searched ALL messages and fetched the newest using BODY.PEEK[]
- Retrieved email with Subject "hermes bodytest 10:33" from davec@polymicro.net
- X-Google-Original-From header shows backup-check@hermes
- Email body contains "body line one" and "body line two"
- Command exited with code 0 and printed first 2500 chars of raw RFC822 message

## Concepts
- IMAP
- imaplib
- Gmail
- BODY.PEEK
- email retrieval

_Importance: 5 · Confidence: 1_
