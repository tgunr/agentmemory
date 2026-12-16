---
type: discovery
title: Skill Definition: Himalaya Email CLI
description: Reviewing productivity-tools skill documentation
resource: agentmemory://observation/obs_mxp3gdae_991d440a5347
tags: ["CLI email client", "IMAP/SMTP configuration", "TOML configuration", "Himalaya CLI", "folder aliases", "discovery"]
timestamp: 2026-12-15T19:28:04.166979+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the 'productivity-tools' skill, which details how to use the Himalaya CLI for email management. This provides the necessary configuration patterns and integration methods for handling email via the terminal.

## Facts
- Himalaya is a CLI email client using IMAP, SMTP, Notmuch, or Sendmail.
- Requires `himalaya` CLI installed and a config file at `~/.config/himalaya/config.toml`.
- Critical configuration warning: Use `folder.aliases.X` (plural) instead of the deprecated `[accounts.NAME.folder.alias]` syntax to avoid duplicate emails on Gmail.
- Integration with Hermes involves terminal tools for reading/searching and piped input for composition.

## Concepts
- CLI email client
- IMAP/SMTP configuration
- TOML configuration
- Himalaya CLI
- folder aliases

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
