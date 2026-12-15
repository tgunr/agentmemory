---
type: discovery
title: Identify himalaya version and configuration
description: Checking installed CLI tool and SMTP settings
resource: agentmemory://observation/obs_mtd9bzag_d85a1e3b0bf8
tags: ["himalaya mail client", "SMTP configuration", "IMAP backend issue", "start-tls", "discovery"]
timestamp: 2026-08-28T18:00:33.637535+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_130019
importance: 3
confidence: 1
---
# Summary

The user checked the installation and configuration of the himalaya mail client. The configuration shows an active SMTP setup for Gmail, but includes a note about a known bug regarding IMAP backends and Sent folder saving.

## Facts
- himalaya version: v1.1.0
- Binary location: /opt/homebrew/bin/himalaya
- SMTP host: smtp.gmail.com on port 587 with start-tls
- Default account: davec@polymicro.net
- Known issue: himalaya fails "cannot add message" if no IMAP backend is configured for Sent folder

## Concepts
- himalaya mail client
- SMTP configuration
- IMAP backend issue
- start-tls

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
