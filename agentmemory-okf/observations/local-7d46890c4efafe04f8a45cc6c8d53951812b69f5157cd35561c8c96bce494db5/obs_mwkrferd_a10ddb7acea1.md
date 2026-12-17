---
type: discovery
title: Himalaya Email CLI Skill Reference
description: Documentation for managing emails via terminal
resource: agentmemory://observation/obs_mwkrferd_a10ddb7acea1
tags: ["CLI email client", "IMAP/SMTP", "TOML configuration", "folder aliases", "himalaya CLI", "discovery"]
timestamp: 2026-11-17T14:00:36.978983+00:00
source: agentmemory
session_id: local-7d46890c4efafe04f8a45cc6c8d53951812b69f5157cd35561c8c96bce494db5
importance: 5
confidence: 1
---
# Summary

The agent retrieved the reference documentation for the Himalaya Email CLI skill. This provides essential configuration patterns, installation steps, and critical warnings regarding folder alias syntax to prevent email duplication.

## Facts
- Himalaya is a CLI email client using IMAP, SMTP, Notmuch, or Sendmail.
- Requires `himalaya` CLI installed and `~/.config/himalaya/config.toml` configured.
- Crucial configuration note: Use `folder.aliases.X` (plural) instead of `folder.alias` (singular) to avoid duplicate SMTP sends on Gmail.
- Recommended to use `--output json` for programmatic parsing.
- Interactive configuration requires PTY mode: `pty=true`.

## Concepts
- CLI email client
- IMAP/SMTP
- TOML configuration
- folder aliases
- himalaya CLI

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
