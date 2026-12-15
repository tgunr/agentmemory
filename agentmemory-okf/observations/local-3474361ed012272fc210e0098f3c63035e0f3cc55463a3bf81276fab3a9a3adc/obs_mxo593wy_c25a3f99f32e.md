---
type: discovery
title: Skill Documentation: Himalaya Email CLI
description: Reviewing productivity-tools reference for email management
resource: agentmemory://observation/obs_mxo593wy_c25a3f99f32e
tags: ["CLI email client", "IMAP/SMTP configuration", "TOML configuration", "himalaya CLI", "folder aliasing", "discovery"]
timestamp: 2026-12-15T03:30:38.482064+00:00
source: agentmemory
session_id: local-3474361ed012272fc210e0098f3c63035e0f3cc55463a3bf81276fab3a9a3adc
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the 'productivity-tools' skill, which covers the Himalaya Email CLI. This documentation provides essential configuration patterns and warns against a specific version-related bug in folder aliasing that causes email duplication.

## Facts
- Himalaya is a CLI email client supporting IMAP, SMTP, Notmuch, and Sendmail.
- Requires external `himalaya` CLI installation and `~/.config/himalaya/config.toml`.
- Critical configuration note: Use `folder.aliases.X` (plural) for version 1.2.0+; the old singular `alias` syntax causes silent failures on Gmail that lead to duplicate emails on retries.
- Hermes integration prefers piped input for composing/replying to ensure reliability.

## Concepts
- CLI email client
- IMAP/SMTP configuration
- TOML configuration
- himalaya CLI
- folder aliasing

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
