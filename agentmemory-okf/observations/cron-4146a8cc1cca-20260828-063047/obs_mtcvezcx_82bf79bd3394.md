---
type: discovery
title: Discover Himalaya configuration and version
description: Inspecting email client setup and SMTP backend
resource: agentmemory://observation/obs_mtcvezcx_82bf79bd3394
tags: ["himalaya email client", "SMTP configuration", "IMAP backend dependency", "start-tls", "discovery"]
timestamp: 2026-08-28T11:30:59.071270+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_063047
importance: 5
confidence: 1
---
# Summary

The system investigated the installation and configuration of the 'himalaya' email client. It identified the SMTP settings and a specific limitation where the client requires an IMAP backend for Sent folder saving, even if SMTP authentication is successful.

## Facts
- himalaya version v1.1.0 is installed via Homebrew at /opt/homebrew/bin/himalaya
- Default account email is davec@polymicro.net
- SMTP backend uses smtp.gmail.com on port 587 with start-tls
- Auth is handled via a command: echo '...'
- Known issue: himalaya fails to add messages if no IMAP backend is configured for the Sent folder

## Concepts
- himalaya email client
- SMTP configuration
- IMAP backend dependency
- start-tls

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
