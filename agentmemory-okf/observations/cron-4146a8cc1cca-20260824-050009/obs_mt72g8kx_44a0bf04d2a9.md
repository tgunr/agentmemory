---
type: discovery
title: Himalaya CLI configuration research
description: Searching for IMAP/SMTP config.toml examples for Himalaya
resource: agentmemory://observation/obs_mt72g8kx_44a0bf04d2a9
tags: ["TOML configuration", "IMAP/SMTP", "start-tls", "CLI email management", "discovery"]
timestamp: 2026-08-24T10:01:17.933929+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260824_050009
importance: 3
confidence: 1
---
# Summary

The search successfully retrieved configuration patterns for the Himalaya email CLI. It identified the specific TOML structure required for IMAP/SMTP accounts, including encryption settings (tls vs start-tls) and authentication command patterns.

## Facts
- Configuration file is located at ~/.config/himalaya/config.toml or ~/.himalayarc
- IMAP backend uses backend.type = "imap"
- IMAP encryption types include "tls" (e.g., port 993)
- SMTP encryption types include "start-tls" (e.g., port 587)
- Authentication can use `backend.auth.cmd` to fetch passwords from tools like `pass`

## Concepts
- TOML configuration
- IMAP/SMTP
- start-tls
- CLI email management

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
