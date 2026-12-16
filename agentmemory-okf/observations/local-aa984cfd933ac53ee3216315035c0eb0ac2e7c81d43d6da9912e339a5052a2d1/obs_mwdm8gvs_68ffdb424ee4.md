---
type: discovery
title: Review Himalaya Email CLI skill documentation
description: Reading references/himalaya.md for productivity tools
resource: agentmemory://observation/obs_mwdm8gvs_68ffdb424ee4
tags: ["CLI email client", "IMAP/SMTP configuration", "TOML configuration", "PTY mode", "himalaya", "discovery"]
timestamp: 2026-11-12T14:00:51.826471+00:00
source: agentmemory
session_id: local-aa984cfd933ac53ee3216315035c0eb0ac2e7c81d43d6da9912e339a5052a2d1
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the Himalaya Email CLI skill. This information establishes the prerequisites, configuration patterns, and critical pitfalls (like the folder alias syntax) for managing emails via terminal tools.

## Facts
- Himalaya is a CLI email client using IMAP, SMTP, Notmuch, or Sendmail.
- Configuration is stored in ~/.config/himalaya/config.toml.
- Critical syntax requirement: Use 'folder.aliases.X' (plural) for folder mapping; older 'folder.alias' syntax is ignored in v1.2.0+ and causes duplicate emails on failure.
- Supports JSON output via '--output json' for programmatic parsing.
- Interactive commands like 'himalaya account configure' require PTY mode.

## Concepts
- CLI email client
- IMAP/SMTP configuration
- TOML configuration
- PTY mode
- himalaya

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
