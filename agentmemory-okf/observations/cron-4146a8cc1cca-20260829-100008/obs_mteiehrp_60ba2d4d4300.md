---
type: Observation
title: Update Hermes cron inbox-triage mail source configuration
description: Updating memory with confirmed himalaya IMAP/SMTP configuration
resource: agentmemory://observation/obs_mteiehrp_60ba2d4d4300
tags: ["himalaya mail client", "IMAP/SMTP configuration", "headless cron jobs", "inbox triage", "observation"]
timestamp: 2026-08-29T15:02:13.615765+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_100008
importance: 5
confidence: 1
---
# Summary

The memory was updated to reflect that the himalaya mail client is now fully configured for both reading and sending mail. This resolves the previous issue where the IMAP backend was missing, enabling the Hermes cron inbox-triage to function headlessly.

## Facts
- himalaya v1.1.0 is installed at /opt/homebrew/bin/himalaya
- Config located at ~/.config/himalaya/config.toml
- Account 'default' (davec@polymicro.net) now has both IMAP (imap.gmail.com:993 tls) and SMTP (smtp.gmail.com:587 start-tls) backends configured
- himalaya envelope list --account default works for headless cron triage
- apple-mcp Mail.app is confirmed to be GUI-only and unsuitable for headless cron jobs

## Concepts
- himalaya mail client
- IMAP/SMTP configuration
- headless cron jobs
- inbox triage

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
