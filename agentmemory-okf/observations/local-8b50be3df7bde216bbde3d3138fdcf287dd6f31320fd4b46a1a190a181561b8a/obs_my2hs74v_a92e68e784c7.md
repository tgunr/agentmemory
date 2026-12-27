---
type: FileRead
title: Himalaya Email CLI skill documentation viewed
description: skill_view returned productivity-tools content from references/himalaya.md
resource: agentmemory://observation/obs_my2hs74v_a92e68e784c7
tags: ["CLI email client", "Himalaya", "IMAP/SMTP configuration", "TOML configuration", "folder aliases", "fileread"]
timestamp: 2026-12-25T04:30:10.975248+00:00
source: agentmemory
session_id: local-8b50be3df7bde216bbde3d3138fdcf287dd6f31320fd4b46a1a190a181561b8a
importance: 3
confidence: 1
---
# Summary

The skill_view tool read references/himalaya.md for the productivity-tools skill. The document describes Himalaya as a terminal email client distinct from the Hermes gateway adapter, covering installation, configuration, and folder alias syntax. A critical v1.2.0+ TOML alias gotcha can cause duplicate emails if the old singular alias syntax is used.

## Facts
- Himalaya is a CLI email client supporting IMAP, SMTP, Notmuch, or Sendmail backends
- Skill is separate from Hermes Email gateway adapter; requires external himalaya CLI
- Config file expected at ~/.config/himalaya/config.toml with IMAP/SMTP credentials
- v1.2.0+ requires folder.aliases.X (plural, dotted keys under [accounts.NAME]); old [accounts.NAME.folder.alias] form is silently ignored
- Incorrect alias syntax on Gmail causes save-to-Sent to fail after SMTP delivery, producing duplicate emails on retry
- skill_view call completed successfully in 35ms

## Concepts
- CLI email client
- Himalaya
- IMAP/SMTP configuration
- TOML configuration
- folder aliases

## Files
- `references/himalaya.md`

_Importance: 3 · Confidence: 1_
