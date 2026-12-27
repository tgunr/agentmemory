---
type: FileRead
title: Read Himalaya email CLI reference (productivity-tools skill)
description: Documentation for terminal-based email management via external himalaya CLI
resource: agentmemory://observation/obs_mtk87cty_2e3f31ff8f80
tags: ["Himalaya CLI", "email management", "IMAP SMTP config", "folder aliases", "fileread"]
timestamp: 2026-09-02T15:03:21.522781+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

Loaded the Himalaya reference documenting installation, configuration, and common operations for terminal email management. Key operational caution: alias syntax must use plural dotted keys to avoid silent failures and duplicate sends on retry.

## Facts
- Himalaya is a CLI email client supporting IMAP/SMTP/Notmuch/Sendmail backends; distinct from Hermes Email gateway adapter
- Requires external `himalaya` CLI, config at ~/.config/himalaya/config.toml, and IMAP/SMTP credentials
- Install via curl script, Homebrew, or cargo; account setup via `himalaya account configure` (interactive, needs PTY)
- Folder aliases must use `folder.aliases.X` (plural dotted keys directly under [accounts.NAME]) in v1.2.0+
- Pre-v1.2.0 `[accounts.NAME.folder.alias]` sub-section form is silently ignored, causing save-to-Sent failures and duplicate emails on retry
- Reading/listing/searching/moving/deleting work directly; composing via piped input recommended; use --output json for structured output

## Concepts
- Himalaya CLI
- email management
- IMAP SMTP config
- folder aliases

## Files
- `references/himalaya.md`

_Importance: 4 · Confidence: 1_
