---
type: FileRead
title: Read himalaya configuration file
description: Checking SMTP settings in config.toml
resource: agentmemory://observation/obs_mtdbgxdn_d7aa7f235420
tags: ["SMTP configuration", "start-tls", "TOML configuration", "IMAP limitation", "fileread"]
timestamp: 2026-08-28T19:00:23.672145+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_140001
importance: 3
confidence: 1
---
# Summary

The user read the configuration for the himalaya mail client. The configuration reveals SMTP settings and a documented workaround for the lack of IMAP support for the Sent folder.

## Facts
- Default account email is davec@polymicro.net
- SMTP host is smtp.gmail.com on port 587 with start-tls
- SMTP authentication uses a command-based password retrieval: echo 'ogzvkjjlculzmlcv'
- A known issue exists where himalaya fails to save to the Sent folder if no IMAP backend is configured

## Concepts
- SMTP configuration
- start-tls
- TOML configuration
- IMAP limitation

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
