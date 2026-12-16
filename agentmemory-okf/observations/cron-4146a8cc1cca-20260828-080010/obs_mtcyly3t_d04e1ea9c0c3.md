---
type: CommandRun
title: Check himalaya version and configuration
description: Verifying installed version and SMTP configuration
resource: agentmemory://observation/obs_mtcyly3t_d04e1ea9c0c3
tags: ["himalaya mail client", "SMTP configuration", "IMAP backend requirement", "start-tls", "commandrun"]
timestamp: 2026-08-28T13:00:22.887453+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_080010
importance: 4
confidence: 1
---
# Summary

The command identifies the installed version of the himalaya mail client and inspects its configuration. It reveals an SMTP setup for Gmail and notes a specific limitation regarding IMAP requirements for saving sent messages.

## Facts
- himalaya version is v1.1.0
- Binary location: /opt/homebrew/bin/himalaya
- SMTP host: smtp.gmail.com on port 587 with start-tls
- Primary account: davec@polymicro.net
- Known issue: himalaya fails with "cannot add message" when no IMAP backend is configured for Sent folder

## Concepts
- himalaya mail client
- SMTP configuration
- IMAP backend requirement
- start-tls

## Files
- `~/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
