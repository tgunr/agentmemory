---
type: CommandRun
title: Read configuration file via hermes-readcfg.py
description: Inspection of account and SMTP backend settings
resource: agentmemory://observation/obs_mtd89s5r_f91f128bfc25
tags: ["SMTP configuration", "STARTTLS", "IMAP backend requirements", "himalaya", "commandrun"]
timestamp: 2026-08-28T17:30:51.465437+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_123012
importance: 5
confidence: 1
---
# Summary

The agent executed a script to read the system configuration. The output reveals SMTP settings for the default account and notes a specific limitation regarding IMAP requirements for the Sent folder in himalaya.

## Facts
- Default account email: davec@polymicro.net
- SMTP host: smtp.gmail.com (port 587)
- Encryption type: start-tls
- Auth mechanism uses a command-based password retrieval via echo
- Known issue: himalaya fails to add messages if no IMAP backend is configured for the Sent folder

## Concepts
- SMTP configuration
- STARTTLS
- IMAP backend requirements
- himalaya

## Files
- `/tmp/hermes-readcfg.py`

_Importance: 5 · Confidence: 1_
