---
type: CommandRun
title: Inspect Hermes email configuration
description: Checking ~/.hermes/.env for IMAP/SMTP settings
resource: agentmemory://observation/obs_mtreee8k_4627e02bf9dc
tags: ["IMAP/SMTP configuration", "environment variables", "Hermes config", "commandrun"]
timestamp: 2026-09-07T15:31:10.865504+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_103055
importance: 4
confidence: 1
---
# Summary

The user attempted to retrieve email configuration via the hermes CLI, which failed, so the fallback checked the .env file directly. This confirmed that email settings (IMAP/SMTP) are defined in the local hermes environment file.

## Facts
- Hermes config command returns "no email config in hermes"
- Email configuration is present in ~/.hermes/.env
- Config includes EMAIL_ADDRESS, EMAIL_PASSWORD, EMAIL_IMAP_HOST, EMAIL_SMTP_HOST, and EMAIL_ALLOWED_USERS
- Config also contains EMAIL_POLL_INTERVAL and EMAIL_HOME_ADDRESS

## Concepts
- IMAP/SMTP configuration
- environment variables
- Hermes config

## Files
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
