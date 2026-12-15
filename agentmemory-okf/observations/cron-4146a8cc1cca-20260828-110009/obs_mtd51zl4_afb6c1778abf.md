---
type: CommandRun
title: Inspect Himalaya configuration and version
description: Checking installed version, SMTP config, and envelope listing functionality
resource: agentmemory://observation/obs_mtd51zl4_afb6c1778abf
tags: ["SMTP configuration", "IMAP backend", "mail client configuration", "himalaya config", "commandrun"]
timestamp: 2026-08-28T16:00:48.999264+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_110009
importance: 5
confidence: 1
---
# Summary

The user inspected the Himalaya mail client configuration and version. The check revealed that while SMTP is configured, envelope listing is currently unavailable due to missing backend configuration, and there is a documented limitation regarding Sent folder IMAP requirements.

## Facts
- Himalaya version: v1.1.0 (macos aarch64)
- SMTP backend configured via smtp.gmail.com on port 587 with start-tls
- Default account email is davec@polymicro.net
- Envelope listing fails with "feature not available" error
- Configuration notes indicate a known issue: fails to add messages if no IMAP backend is configured for the Sent folder

## Concepts
- SMTP configuration
- IMAP backend
- mail client configuration
- himalaya config

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
