---
type: discovery
title: Himalaya Email CLI Skill Documentation
description: Details on Himalaya email client integration and configuration
resource: agentmemory://observation/obs_mxnlvbnc_c716fd7ac0a5
tags: ["CLI email client", "IMAP/SMTP configuration", "TOML configuration", "himalaya CLI", "folder aliases", "discovery"]
timestamp: 2026-12-14T18:28:02.616358+00:00
source: agentmemory
session_id: local-f7f8566778c4dcab6a676f8fefd9757895813f0c135e9e4b11cccd424c889d60
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the Himalaya productivity tool. This provides essential configuration patterns, installation steps, and a critical warning regarding folder alias syntax to prevent duplicate email sends.

## Facts
- Himalaya is a terminal-based email client using IMAP, SMTP, Notmuch, or Sendmail.
- Configuration is typically stored in `~/.config/himalaya/config.toml`.
- Critical syntax warning: Himalaya v1.2.0+ requires `folder.aliases.X` (plural) instead of the deprecated `[accounts.NAME.folder.alias]` format.
- Incorrect alias syntax causes non-zero exit codes on send operations, which can lead to duplicate emails if retried.
- Integration recommendation: Use piped input for composing/replying to ensure reliability.

## Concepts
- CLI email client
- IMAP/SMTP configuration
- TOML configuration
- himalaya CLI
- folder aliases

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
