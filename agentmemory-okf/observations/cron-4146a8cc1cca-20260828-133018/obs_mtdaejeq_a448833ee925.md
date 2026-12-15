---
type: CommandRun
title: Inspect Himalaya CLI installation and configuration
description: Checking binary location, config file, and account status
resource: agentmemory://observation/obs_mtdaejeq_a448833ee925
tags: ["SMTP configuration", "IMAP backend limitation", "CLI configuration management", "himalaya", "commandrun"]
timestamp: 2026-08-28T18:30:32.640419+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_133018
importance: 5
confidence: 1
---
# Summary

The command verified the Himalaya installation and its configuration settings. It revealed that while SMTP is functional, the tool currently requires an IMAP backend to avoid "cannot add message" errors, which is a known limitation handled by a fallback script.

## Facts
- Himalaya binary is located at /opt/homebrew/bin/himalaya (version 1.1.0 via symlink)
- Configuration is stored at /Users/davec/.config/himalaya/config.toml
- Default account 'default' uses SMTP (smtp.gmail.com:587) with start-tls
- Himalaya has a known limitation: fails to add messages if no IMAP backend is configured for the Sent folder
- SMTP authentication succeeds via TLS handshake and login despite the IMAP error

## Concepts
- SMTP configuration
- IMAP backend limitation
- CLI configuration management
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
