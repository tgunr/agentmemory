---
type: discovery
title: Inspect Himalaya configuration and version
description: Checking installed version and account configurations
resource: agentmemory://observation/obs_mxoj6cvk_21b07685a152
tags: ["himalaya mail client", "TOML configuration", "IMAP/SMTP configuration", "environment variable injection", "discovery"]
timestamp: 2026-12-15T10:00:24.752466+00:00
source: agentmemory
session_id: local-aad05d5a2c0fee853efb2a99545f5de722156422778320eeadf85c9ed888fd10
importance: 3
confidence: 1
---
# Summary

The user investigated the environment to verify the installation of the Himalaya mail client. The discovery revealed the active configuration, including account details and the mechanism used to securely fetch passwords from a hidden environment file.

## Facts
- himalaya version is v2.1.0
- Binary location: /opt/homebrew/bin/himalaya
- Config file location: ~/.config/himalaya/config.toml
- Two accounts configured: 'default' (davec@mac.com) and 'gmail' (davec@carltontc.com)
- Passwords are retrieved via bash commands querying $HOME/.hermes/.env

## Concepts
- himalaya mail client
- TOML configuration
- IMAP/SMTP configuration
- environment variable injection

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
