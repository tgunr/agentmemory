---
type: CommandRun
title: Inspect himalaya installation and configuration
description: Checking binary version, config, and IMAP backend status
resource: agentmemory://observation/obs_mtcuclfn_ea0c0cca93ce
tags: ["himalaya email client", "SMTP configuration", "IMAP backend", "TOML configuration", "commandrun"]
timestamp: 2026-08-28T11:01:08.097558+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_060046
importance: 5
confidence: 1
---
# Summary

The user inspected the himalaya CLI environment. The configuration shows a functional SMTP setup but reveals that envelope listing fails because no IMAP backend is configured, which is a known limitation noted in the config comments.

## Facts
- himalaya version: v1.1.0 (macOS aarch64)
- Binary location: /opt/homebrew/bin/himalaya
- Configured SMTP host: smtp.gmail.com on port 587 (start-tls)
- Configured default account: davec@polymicro.net
- Command 'himalaya envelope list' failed with 'feature not available'

## Concepts
- himalaya email client
- SMTP configuration
- IMAP backend
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
