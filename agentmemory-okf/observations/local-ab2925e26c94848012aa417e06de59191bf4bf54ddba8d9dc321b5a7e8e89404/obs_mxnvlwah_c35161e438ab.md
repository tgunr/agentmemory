---
type: discovery
title: Himalaya configuration and Hermes cron jobs inspection
description: Exploring email client settings and scheduled tasks
resource: agentmemory://observation/obs_mxnvlwah_c35161e438ab
tags: ["himalaya email client", "imap/smtp configuration", "credential management", "cron jobs", "environment variables", "discovery"]
timestamp: 2026-12-14T23:00:38.969709+00:00
source: agentmemory
session_id: local-ab2925e26c94848012aa417e06de59191bf4bf54ddba8d9dc321b5a7e8e89404
importance: 4
confidence: 1
---
# Summary

The user inspected the Himalaya email client configuration and the Hermes cron job directory. This reveals how credentials are managed via environment files and provides insight into the scheduled tasks running in the system.

## Facts
- Himalaya v2.1.0 is installed at /opt/homebrew/bin/himalaya
- Configured accounts include 'default' (davec@mac.com) and 'gmail' (davec@carltontc.com)
- Passwords are retrieved via bash commands from $HOME/.hermes/.env
- Hermes cron jobs directory located at ~/.hermes/cron/
- Multiple .lock files exist in ~/.hermes/cron/

## Concepts
- himalaya email client
- imap/smtp configuration
- credential management
- cron jobs
- environment variables

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/.env`
- `~/.hermes/cron/jobs.json`

_Importance: 4 · Confidence: 1_
