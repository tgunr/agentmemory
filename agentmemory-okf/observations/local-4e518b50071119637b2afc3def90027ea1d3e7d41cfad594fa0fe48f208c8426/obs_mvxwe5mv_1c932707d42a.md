---
type: FileRead
title: Read Himalaya Email CLI documentation
description: Reviewing the productivity-tools skill reference
resource: agentmemory://observation/obs_mvxwe5mv_1c932707d42a
tags: ["CLI email client", "IMAP/SMTP", "TOML configuration", "folder aliasing", "PTY mode", "fileread"]
timestamp: 2026-11-01T14:00:54.533124+00:00
source: agentmemory
session_id: local-4e518b50071119637b2afc3def90027ea1d3e7d41cfad594fa0fe48f208c8426
importance: 4
confidence: 1
---
# Summary

The agent read the documentation for the Himalaya Email CLI skill. This provides the necessary technical details for managing emails via terminal, including configuration syntax, installation methods, and specific warnings about folder aliasing to prevent duplicate SMTP sends.

## Facts
- Himalaya is a CLI email client supporting IMAP, SMTP, Notmuch, and Sendmail.
- Requires a configuration file at `~/.config/himalaya/config.toml`.
- Critical configuration note: use `folder.aliases.X` (plural) instead of the deprecated `[accounts.NAME.folder.alias]` to avoid duplicate emails on Gmail.
- Supports `--output json` for programmatic parsing.
- Interactive commands like `himalaya account configure` require PTY mode.

## Concepts
- CLI email client
- IMAP/SMTP
- TOML configuration
- folder aliasing
- PTY mode

## Files
- `references/himalaya.md`

_Importance: 4 · Confidence: 1_
