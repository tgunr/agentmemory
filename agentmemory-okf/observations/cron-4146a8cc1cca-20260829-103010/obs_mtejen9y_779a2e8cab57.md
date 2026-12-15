---
type: CommandRun
title: Verify himalaya installation and accounts
description: Checking environment for mail client configuration
resource: agentmemory://observation/obs_mtejen9y_779a2e8cab57
tags: ["himalaya email client", "IMAP", "SMTP", "CLI configuration", "commandrun"]
timestamp: 2026-08-29T15:30:20.373308+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_103010
importance: 3
confidence: 1
---
# Summary

The user ran commands to locate the himalaya binary, check its version, and list configured email accounts. This confirms the tool is available and identifies the existing 'default' account configuration.

## Facts
- himalaya is installed at /opt/homebrew/bin/himalaya
- himalaya version is v1.1.0
- himalaya build features: smtp, wizard, pgp-commands, imap, maildir, sendmail
- One account exists: 'default' using IMAP and SMTP backends, set as default

## Concepts
- himalaya email client
- IMAP
- SMTP
- CLI configuration

_Importance: 3 · Confidence: 1_
