---
type: discovery
title: Himalaya CLI configuration inspection
description: Checking installed location and IMAP/SMTP account settings
resource: agentmemory://observation/obs_mxnn1jn8_0d0aa4138668
tags: ["CLI configuration", "IMAP/SMTP", "environment variable injection", "himalaya", "discovery"]
timestamp: 2026-12-14T19:00:52.532931+00:00
source: agentmemory
session_id: local-005d2ce693dbc9d7ff9770d337117f2f597cb752404cf4c58f8f1607438f11fa
importance: 4
confidence: 1
---
# Summary

The user inspected the Himalaya CLI installation and its configuration file. The configuration reveals how email credentials for iCloud and Gmail are dynamically fetched from a local environment file via bash commands.

## Facts
- himalaya binary located at /opt/homebrew/bin/himalaya
- Config file located at ~/.config/himalaya/config.toml
- Uses shell commands to retrieve passwords from $HOME/.hermes/.env
- Two accounts configured: 'default' (iCloud) and 'gmail'

## Concepts
- CLI configuration
- IMAP/SMTP
- environment variable injection
- himalaya

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
