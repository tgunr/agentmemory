---
type: discovery
title: Skill Documentation: Himalaya Email CLI
description: Retrieved documentation for productivity-tools skill
resource: agentmemory://observation/obs_mxo7ebaz_f24c932844ef
tags: ["CLI email client", "IMAP/SMTP configuration", "TOML configuration", "folder aliases", "Himalaya CLI", "discovery"]
timestamp: 2026-12-15T04:30:40.571595+00:00
source: agentmemory
session_id: local-bdd11de7cfbbba71aae209a4c6343598f2a5b662917e6de18542865dfff8a9b1
importance: 5
confidence: 1
---
# Summary

The agent accessed the documentation for the Himalaya Email CLI skill. This provides essential configuration requirements and a critical warning regarding folder alias syntax to prevent duplicate email delivery during error recovery.

## Facts
- Himalaya is a CLI email client using IMAP, SMTP, Notmuch, or Sendmail.
- Requires `himalaya` CLI installed and `~/.config/himalaya/config.toml` for configuration.
- Critical configuration warning: Use `folder.aliases.X` (plural) for Himalaya v1.2.0+; the old `[accounts.NAME.folder.alias]` (singular) syntax causes silent failure in folder lookups, leading to duplicate emails on retries.
- Integration with Hermes suggests using piped input (`cat << EOF | himalaya template send`) for composing/replying.

## Concepts
- CLI email client
- IMAP/SMTP configuration
- TOML configuration
- folder aliases
- Himalaya CLI

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
