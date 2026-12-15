---
type: discovery
title: Himalaya Email CLI Skill Documentation
description: Reviewing productivity-tools skill documentation
resource: agentmemory://observation/obs_mxnmd1f5_06e13d93f0b7
tags: ["CLI email client", "IMAP/SMTP", "TOML configuration", "folder aliases", "himalaya", "discovery"]
timestamp: 2026-12-14T18:41:49.169120+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the Himalaya Email CLI skill. This documentation details installation, configuration, and a critical warning regarding folder alias syntax in version 1.2.0+ to avoid duplicate email sends.

## Facts
- Himalaya is a CLI email client using IMAP/SMTP/Notmuch/Sendmail backends.
- Configuration is stored in ~/.config/himalaya/config.toml.
- Himalaya v1.2.0+ requires specific plural folder alias syntax: folder.aliases.X under the account section.
- Incorrect alias syntax (singular 'alias') causes save-to-sent failures and potential duplicate emails on retries.
- Recommended composition method is piped input for reliability.

## Concepts
- CLI email client
- IMAP/SMTP
- TOML configuration
- folder aliases
- himalaya

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
