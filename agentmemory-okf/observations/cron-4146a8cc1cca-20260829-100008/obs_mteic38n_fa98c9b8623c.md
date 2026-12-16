---
type: discovery
title: Inspect himalaya installation and configuration
description: Checking version and IMAP/SMTP account settings
resource: agentmemory://observation/obs_mteic38n_fa98c9b8623c
tags: ["himalaya email client", "IMAP", "SMTP", "TOML configuration", "discovery"]
timestamp: 2026-08-29T15:00:21.476465+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_100008
importance: 4
confidence: 1
---
# Summary

The user checked the installed version of the himalaya email client and inspected its configuration file. The configuration reveals IMAP and SMTP settings for a Gmail account with credentials being handled via shell commands.

## Facts
- himalaya v1.1.0 is installed at /opt/homebrew/bin/himalaya
- Configuration is located at ~/.config/himalaya/config.toml
- Default account uses imap.gmail.com (IMAP) and smtp.gmail.com (SMTP)
- Authentication uses a command-based password retrieval via echo

## Concepts
- himalaya email client
- IMAP
- SMTP
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
