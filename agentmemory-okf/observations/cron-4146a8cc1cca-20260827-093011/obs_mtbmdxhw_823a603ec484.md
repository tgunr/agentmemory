---
type: discovery
title: Inspect himalaya CLI and environment
description: Checking installed mail client and configuration presence
resource: agentmemory://observation/obs_mtbmdxhw_823a603ec484
tags: ["himalaya CLI", "mail client configuration", "IMAP/SMTP", "discovery"]
timestamp: 2026-08-27T14:30:27.281304+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_093011
importance: 3
confidence: 1
---
# Summary

The system inspected the local environment to locate the himalaya CLI and its configuration. This was done to understand the available mail client capabilities and check for existing Google Workspace integrations or related environment configurations.

## Facts
- himalaya CLI version v1.1.0 is installed at /opt/homebrew/bin/himalaya
- himalaya build features: +smtp, +wizard, +pgp-commands, +imap, +maildir, +sendmail
- Configuration exists at ~/.config/himalaya/config.toml
- No google-workspace skill found in ~/.hermes/skills/
- No mail-related environment variables (IMAP/SMTP/Gmail) are currently set

## Concepts
- himalaya CLI
- mail client configuration
- IMAP/SMTP

## Files
- `~/.config/himalaya/config.toml`
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
