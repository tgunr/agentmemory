---
type: CommandRun
title: Inspect Himalaya installation and configuration
description: Checking version, config files, and account settings
resource: agentmemory://observation/obs_mxo0yvrw_3d0ee981dc3d
tags: ["himalaya mail client", "imap configuration", "smtp configuration", "TOML configuration", "commandrun"]
timestamp: 2026-12-15T01:30:42.908964+00:00
source: agentmemory
session_id: local-1e1a7c9949a0ac331154645e46faadc9db2d5d89ad074eb7edb14060cf384b79
importance: 3
confidence: 1
---
# Summary

The user ran a diagnostic command to locate the Himalaya binary, check its version, and inspect the existing configuration file. This reveals the installed version and the email account structures configured for the mail client.

## Facts
- Himalaya version 2.1.0 is installed at /opt/homebrew/bin/himalaya
- Supports imap, smtp, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir
- Config file located at ~/.config/himalaya/config.toml
- Configured accounts include 'default' (davec@mac.com) and 'gmail' (davec@carltontc.com)
- Passwords are managed via external commands (redacted in output)

## Concepts
- himalaya mail client
- imap configuration
- smtp configuration
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
