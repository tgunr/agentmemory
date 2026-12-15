---
type: FileRead
title: Read Himalaya SMTP configuration
description: /Users/davec/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mtbfzak6_0a2017d1e769
tags: ["SMTP configuration", "start-tls", "IMAP backend limitation", "himalaya config", "fileread"]
timestamp: 2026-08-27T11:31:06.610444+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_063018
importance: 3
confidence: 1
---
# Summary

The configuration file for the Himalaya email client was retrieved. It defines an SMTP backend for Gmail but contains a known limitation regarding IMAP/Sent folder synchronization.

## Facts
- Default account email is davec@polymicro.net
- SMTP host is smtp.gmail.com on port 587 using start-tls
- Auth uses a command-based password retrieval: echo 'ogzvkjjlculzmlcv'
- Himalaya fails to save to 'Sent' folder if no IMAP backend is configured

## Concepts
- SMTP configuration
- start-tls
- IMAP backend limitation
- himalaya config

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
