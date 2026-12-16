---
type: discovery
title: System environment and mail client audit
description: Checking installed mail tools and configuration states
resource: agentmemory://observation/obs_mtcr5k61_8239e3cc03a4
tags: ["himalaya mail client", "SMTP configuration", "gcloud authentication", "mail synchronization", "discovery"]
timestamp: 2026-08-28T09:31:41.014963+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_043040
importance: 3
confidence: 1
---
# Summary

The system was audited for mail-related utilities and cloud credentials. Found himalaya configured for SMTP but lacking local mail synchronization tools like mbsync.

## Facts
- himalaya is installed at /opt/homebrew/bin/himalaya
- himalaya has one default account configured for SMTP
- himalaya configuration is located at ~/.config/himalaya/config.toml
- mbsync and offlineimap are not installed
- gcloud is installed with active account davec@polymicro.net

## Concepts
- himalaya mail client
- SMTP configuration
- gcloud authentication
- mail synchronization

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
