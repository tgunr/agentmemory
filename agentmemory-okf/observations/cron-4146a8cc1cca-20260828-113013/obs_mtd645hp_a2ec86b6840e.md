---
type: CommandRun
title: Inspect Himalaya configuration and version
description: Checking terminal availability and SMTP settings
resource: agentmemory://observation/obs_mtd645hp_a2ec86b6840e
tags: ["himalaya mail client", "SMTP configuration", "IMAP backend limitation", "start-tls", "commandrun"]
timestamp: 2026-08-28T16:30:29.579311+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_113013
importance: 5
confidence: 1
---
# Summary

The user executed a diagnostic command to verify the installed version of the Himalaya mail client and inspect its configuration. This revealed the SMTP setup and a specific known limitation regarding IMAP requirements for saving sent messages.

## Facts
- Himalaya version is v1.1.0 installed at /opt/homebrew/bin/himalaya
- Default account email is davec@polymicro.net
- SMTP backend uses smtp.gmail.com on port 587 with start-tls
- Auth uses a command-based password provider: echo 'ogzvkjjlculzmlcv'
- Known issue: Himalaya fails with "cannot add message" if no IMAP backend is configured for Sent folder

## Concepts
- himalaya mail client
- SMTP configuration
- IMAP backend limitation
- start-tls

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
