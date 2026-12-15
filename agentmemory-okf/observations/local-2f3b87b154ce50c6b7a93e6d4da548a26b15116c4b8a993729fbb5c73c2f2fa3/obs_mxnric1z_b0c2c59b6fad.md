---
type: discovery
title: System Discovery: Himalaya Email Client Configuration
description: Inspecting email client setup and Hermes environment
resource: agentmemory://observation/obs_mxnric1z_b0c2c59b6fad
tags: ["CLI email client", "himalaya email client", "environment variable injection", "TOML configuration", "imap/smtp configuration", "discovery"]
timestamp: 2026-12-14T21:05:54.311587+00:00
source: agentmemory
session_id: local-2f3b87b154ce50c6b7a93e6d4da548a26b15116c4b8a993729fbb5c73c2f2fa3
importance: 5
confidence: 1
---
# Summary

The user executed a diagnostic command to identify the email client environment. This revealed the presence of Himalaya, its configuration structure, and the mechanism used to fetch credentials from a local .env file.

## Facts
- Himalaya v2.1.0 is installed via Homebrew at /opt/homebrew/bin/himalaya
- Configured accounts: 'default' (davec@mac.com) and 'gmail' (davec@carltontc.com)
- Passwords are dynamically retrieved from $HOME/.hermes/.env using bash commands
- Himalaya configuration is located at ~/.config/himalaya/config.toml
- Hermes cron/process locks are present in ~/.hermes/cron/

## Concepts
- CLI email client
- himalaya email client
- environment variable injection
- TOML configuration
- imap/smtp configuration

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/.env`
- `~/.hermes/cron/`

_Importance: 5 · Confidence: 1_
