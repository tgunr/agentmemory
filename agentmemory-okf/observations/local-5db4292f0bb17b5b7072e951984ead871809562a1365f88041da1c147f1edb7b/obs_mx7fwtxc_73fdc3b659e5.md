---
type: file_edit
title: Update Himalaya IMAP configuration
description: Modify imap.sasl.plain.password.command format in config.toml
resource: agentmemory://observation/obs_mx7fwtxc_73fdc3b659e5
tags: ["TOML configuration", "IMAP authentication", "SASL plain", "command argument parsing", "file_edit"]
timestamp: 2026-12-03T10:56:56.448539+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

The user updated the Himalaya email client configuration to change how the IMAP password command is formatted. This converts the command from a shell string to a list/array format, likely for better argument handling by the application.

## Facts
- Changed imap.sasl.plain.password.command from a single string to a list of strings
- The new format uses ["echo", "password"] instead of "echo 'password'"
- Configuration file is located at /Users/davec/.config/himalaya/config.toml

## Concepts
- TOML configuration
- IMAP authentication
- SASL plain
- command argument parsing

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
