---
type: CommandRun
title: Inspect Himalaya installation and configuration
description: Checking version, binary path, and IMAP account settings
resource: agentmemory://observation/obs_mxnyuycn_d008a7a28459
tags: ["himalaya mail client", "IMAP configuration", "TOML configuration", "macOS aarch64", "commandrun"]
timestamp: 2026-12-15T00:31:40.391183+00:00
source: agentmemory
session_id: local-63ef0e08c64efce856783310363a6b6ed2855b0b4c19d5146dffdd0408066ed2
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command to identify the location and version of the Himalaya mail client and inspect its configuration. This confirms the environment has Himalaya set up with both iCloud (me.com) and Gmail IMAP accounts.

## Facts
- Himalaya version 2.1.0 is installed at /opt/homebrew/bin/himalaya
- Binary features include: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Default account uses imaps://imap.mail.me.com:993
- Gmail account uses imaps://imap.gmail.com:993
- Configuration file is located at ~/.config/himalaya/config.toml

## Concepts
- himalaya mail client
- IMAP configuration
- TOML configuration
- macOS aarch64

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
