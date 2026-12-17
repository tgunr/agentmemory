---
type: discovery
title: Himalaya Email CLI Skill Documentation
description: Reviewing references/himalaya.md for productivity tools
resource: agentmemory://observation/obs_mvzbue6d_880296f44f3a
tags: ["CLI email client", "IMAP/SMTP", "TOML configuration", "folder aliases", "PTY mode", "discovery"]
timestamp: 2026-11-02T14:01:12.514682+00:00
source: agentmemory
session_id: local-b2dcb2f537fa00bc626b3d85c154de6590c84951127b801d9e48c0c3cf23a913
importance: 5
confidence: 1
---
# Summary

The user retrieved documentation for the Himalaya Email CLI skill. This provides technical details on installation, configuration (including a specific pitfall regarding folder aliases and duplicate emails), and integration patterns for the agent.

## Facts
- Himalaya is a CLI email client using IMAP, SMTP, Notmuch, or Sendmail.
- Requires `himalaya` CLI installed and `~/.config/himalaya/config.toml` configured.
- Critical configuration warning: Use `folder.aliases.X` (plural) instead of the deprecated `[accounts.NAME.folder.alias]` to avoid SMTP duplicate sending on Gmail.
- Integration recommends using `--output json` for programmatic parsing.
- Interactive wizards require `pty=true` in the terminal tool.

## Concepts
- CLI email client
- IMAP/SMTP
- TOML configuration
- folder aliases
- PTY mode

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
