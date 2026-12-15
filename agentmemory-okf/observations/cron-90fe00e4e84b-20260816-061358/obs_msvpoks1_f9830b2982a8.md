---
type: discovery
title: Skill Discovery: Himalaya CLI
description: Information about the himalaya email management skill
resource: agentmemory://observation/obs_msvpoks1_f9830b2982a8
tags: ["CLI email client", "IMAP/SMTP", "TOML configuration", "folder aliasing", "discovery"]
timestamp: 2026-08-16T11:18:24.037568+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260816_061358
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'himalaya' skill, which enables email management (read, list, search, move, delete, send) via the terminal. This skill is distinct from the Hermes Email gateway and relies on the external Himalaya CLI.

## Facts
- Himalaya is a CLI email client using IMAP, SMTP, Notmuch, or Sendmail backends.
- Requires the external `himalaya` CLI tool installed on the system.
- Configuration is stored at `~/.config/himalaya/config.toml`.
- Critical configuration note: Use `folder.aliases.X` (plural) syntax for v1.2.0+ to avoid duplicate email sends on Gmail.
- Supports structured output via `--output json`.

## Concepts
- CLI email client
- IMAP/SMTP
- TOML configuration
- folder aliasing

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
