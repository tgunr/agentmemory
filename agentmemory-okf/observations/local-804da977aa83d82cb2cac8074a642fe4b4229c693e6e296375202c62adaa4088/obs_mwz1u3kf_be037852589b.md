---
type: FileRead
title: Read Himalaya CLI skill documentation
description: Reviewing productivity-tools skill for email management
resource: agentmemory://observation/obs_mwz1u3kf_be037852589b
tags: ["CLI email client", "IMAP/SMTP configuration", "TOML configuration", "himalaya CLI", "folder aliases", "fileread"]
timestamp: 2026-11-27T14:00:44.943714+00:00
source: agentmemory
session_id: local-804da977aa83d82cb2cac8074a642fe4b4229c693e6e296375202c62adaa4088
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the 'productivity-tools' skill, specifically detailing how to use the Himalaya CLI for email operations. This includes setup requirements, configuration syntax, and a critical warning regarding folder alias syntax to prevent duplicate SMTP sends.

## Facts
- Himalaya is a CLI email client supporting IMAP, SMTP, Notmuch, or Sendmail.
- Requires `himalaya` CLI installed and a config file at `~/.config/himalaya/config.toml`.
- Critical configuration detail: Use `folder.aliases.X` syntax (v1.2.0+) instead of the old singular `alias` syntax to avoid duplicate emails on Gmail due to incorrect exit codes.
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
