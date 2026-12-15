---
type: FileRead
title: Read himalaya configuration
description: Inspecting /Users/davec/.config/himalaya/config.toml
resource: agentmemory://observation/obs_mtcr5vbk_77a4fce24871
tags: ["SMTP configuration", "TOML configuration", "himalaya mail client", "STARTTLS", "fileread"]
timestamp: 2026-08-28T09:31:55.469105+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_043040
importance: 3
confidence: 1
---
# Summary

The user read the configuration file for the himalaya mail client. The file reveals SMTP settings and a documented limitation regarding the lack of IMAP backend support for the Sent folder.

## Facts
- Default account email is davec@polymicro.net
- SMTP host is smtp.gmail.com on port 587 with start-tls
- Authentication uses a password provided via echo command
- A known issue exists where himalaya fails to save to 'Sent' folder without an IMAP backend configured

## Concepts
- SMTP configuration
- TOML configuration
- himalaya mail client
- STARTTLS

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
