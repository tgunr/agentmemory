---
type: discovery
title: Himalaya configuration analysis for Hermes cron
description: Diagnosing inability to read inbox via himalaya
resource: agentmemory://observation/obs_mtctbrnr_adc33348cb2d
tags: ["IMAP backend configuration", "headless cron execution", "himalaya configuration", "SMTP vs IMAP", "discovery"]
timestamp: 2026-08-28T10:32:29.892624+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_053045
importance: 6
confidence: 1
---
# Summary

Investigation revealed that while himalaya is installed, the configuration lacks an IMAP backend for the 'default' account, preventing inbox triage. A fix requires adding a message.read backend using an IMAP host and Gmail app password.

## Facts
- Himalaya v1.1.0 is installed at /opt/homebrew/bin/himalaya
- Config located at ~/.config/himalaya/config.toml
- Current 'default' account (davec@polymicro.net) only has SMTP (message.send) configured
- IMAP (message.read) backend is missing, causing 'himalaya envelope list' to fail
- apple-mcp Mail.app is unsuitable for headless cron as it hangs

## Concepts
- IMAP backend configuration
- headless cron execution
- himalaya configuration
- SMTP vs IMAP

## Files
- `~/.config/himalaya/config.toml`
- `/opt/homebrew/bin/himalaya`

_Importance: 6 · Confidence: 1_
