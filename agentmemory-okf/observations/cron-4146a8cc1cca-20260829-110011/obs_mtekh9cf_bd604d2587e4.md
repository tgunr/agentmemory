---
type: CommandRun
title: Verify Himalaya installation and configuration
description: Checking himalaya version and IMAP/SMTP account settings
resource: agentmemory://observation/obs_mtekh9cf_bd604d2587e4
tags: ["himalaya email client", "IMAP", "SMTP", "TOML configuration", "commandrun"]
timestamp: 2026-08-29T16:00:21.898690+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_110011
importance: 4
confidence: 1
---
# Summary

The user checked the existence, version, and configuration of the Himalaya email client. The output reveals the active IMAP/SMTP backend settings and the account structure for davec@polymicro.net.

## Facts
- Himalaya v1.1.0 is installed at /opt/homebrew/bin/himalaya
- Build features: smtp, wizard, pgp-commands, imap, maildir, sendmail
- Default account uses imap.gmail.com (port 993) and smtp.gmail.com (port 587)
- Authentication uses password type via auth.cmd echo commands

## Concepts
- himalaya email client
- IMAP
- SMTP
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
