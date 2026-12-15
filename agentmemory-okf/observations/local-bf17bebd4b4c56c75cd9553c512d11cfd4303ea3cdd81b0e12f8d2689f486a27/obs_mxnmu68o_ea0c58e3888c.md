---
type: discovery
title: Skill Discovery: Himalaya Email CLI
description: Reviewing references/himalaya.md for email management capabilities
resource: agentmemory://observation/obs_mxnmu68o_ea0c58e3888c
tags: ["CLI email client", "IMAP/SMTP", "TOML configuration", "folder aliases", "idempotency", "discovery"]
timestamp: 2026-12-14T18:55:08.568246+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

The agent retrieved documentation for the Himalaya Email CLI skill. This provides the technical requirements, configuration patterns, and a specific warning about folder alias syntax to prevent duplicate email sending during error recovery.

## Facts
- Himalaya is a CLI email client using IMAP, SMTP, Notmuch, or Sendmail.
- Requires external `himalaya` CLI installation and `~/.config/himalaya/config.toml` configuration.
- Critical syntax note: Folder aliases must use `folder.aliases.X` (plural/dotted) for v1.2.0+; using the old `[accounts.NAME.folder.alias]` format causes SMTP success but command failure, potentially leading to duplicate emails on retries.
- Integration with Hermes is via terminal tools for reading/searching/deleting, and piped input for composing/sending.

## Concepts
- CLI email client
- IMAP/SMTP
- TOML configuration
- folder aliases
- idempotency

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
