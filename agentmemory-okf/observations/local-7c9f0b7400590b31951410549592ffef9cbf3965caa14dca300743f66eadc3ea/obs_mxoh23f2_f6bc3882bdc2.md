---
type: discovery
title: Inspect Himalaya configuration and environment
description: Checking installed version and email account settings
resource: agentmemory://observation/obs_mxoh23f2_f6bc3882bdc2
tags: ["himalaya mail client", "IMAP/SMTP configuration", "dynamic credential retrieval", "TOML configuration", "discovery"]
timestamp: 2026-12-15T09:01:06.638584+00:00
source: agentmemory
session_id: local-7c9f0b7400590b31951410549592ffef9cbf3965caa14dca300743f66eadc3ea
importance: 4
confidence: 1
---
# Summary

The user investigated the Himalaya mail client installation and configuration. They identified how credentials are dynamically fetched from a hidden Hermes environment file using bash commands.

## Facts
- Himalaya version 2.1.0 is installed at /opt/homebrew/bin/himalaya
- Configuration is located at ~/.config/himalaya/config.toml
- Passwords for imap/smtp are retrieved via shell commands from $HOME/.hermes/.env
- Two accounts configured: default (davec@mac.com) and gmail (davec@carltontc.com)

## Concepts
- himalaya mail client
- IMAP/SMTP configuration
- dynamic credential retrieval
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
