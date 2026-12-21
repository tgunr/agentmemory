---
type: Search
title: Himalaya IMAP config.toml examples found via web search
description: Search results for himalaya v1.1.0 config.toml message.read backend imap example
resource: agentmemory://observation/obs_mtehb7z9_cd27c9dca22e
tags: ["himalaya", "config.toml", "IMAP backend", "email client configuration", "TOML configuration", "search"]
timestamp: 2026-08-29T14:31:41.342658+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_093007
importance: 4
confidence: 1
---
# Summary

A web search returned configuration examples for the Himalaya CLI email client, showing how to configure IMAP backends in ~/.config/himalaya/config.toml. The results include sample TOML blocks for IMAP/SMTP accounts, notes on v1.2.0 alias syntax changes, and details about the interactive config wizard. This information is useful for setting up or migrating Himalaya email configuration.

## Facts
- Himalaya is a CLI email client supporting IMAP/SMTP/JMAP/Maildir backends
- Configuration file is loaded from ~/.config/himalaya/config.toml (first valid path among multiple candidates)
- Example IMAP account config: backend.type = "imap", backend.host = "imap.example.com", backend.port = 993, backend.login, backend.auth.type = "password"
- Outgoing mail uses message.send.backend.type = "smtp" with corresponding host, port, login, and auth settings
- v1.2.0 changed folder alias syntax; pre-v1.2.0 used [accounts.NAME.folder.alias] sub-section (singular alias)
- Config wizard prompts for account name/email, runs provider discovery (PACC, Thunderbird Autoconfiguration, RFC 6186 SRV, RFC 8620 JMAP in parallel)
- Config sample available at github.com/pimalaya/himalaya/blob/master/config.sample.toml

## Concepts
- himalaya
- config.toml
- IMAP backend
- email client configuration
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`
- `https://github.com/pimalaya/himalaya/blob/master/config.sample.toml`

_Importance: 4 · Confidence: 1_
