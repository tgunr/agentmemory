---
type: discovery
title: Review Himalaya Email CLI skill documentation
description: Documentation for the productivity-tools skill in references/himalaya.md
resource: agentmemory://observation/obs_mw6h0jdf_55ee9605480a
tags: ["CLI email client", "IMAP/SMTP configuration", "TOML configuration", "JSON output parsing", "PTY mode", "discovery"]
timestamp: 2026-11-07T14:00:20.496899+00:00
source: agentmemory
session_id: local-1b7166da4a86c4b067c2593ddd740dfc4816cd29cc53ac4dc5aaa95822caa66f
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the Himalaya Email CLI skill. This provides essential configuration requirements, installation steps, and critical warnings regarding folder alias syntax to prevent duplicate email sends.

## Facts
- Himalaya is a CLI email client supporting IMAP, SMTP, Notmuch, or Sendmail.
- Requires `himalaya` CLI installed and `~/.config/himalaya/config.toml` configured.
- Critical syntax detail: Use `folder.aliases.X` (plural) for configuration; the older `folder.alias` syntax is broken in v1.2.0+ and causes duplicate emails on error.
- Recommended for agent use: `--output json` for parsing and PTY mode for interactive wizards.
- Composition is best handled via piped input rather than interactive $EDITOR.

## Concepts
- CLI email client
- IMAP/SMTP configuration
- TOML configuration
- JSON output parsing
- PTY mode

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
